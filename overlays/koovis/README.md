# Koovis

Discord로 대화하는 개인 AI 에이전트(Claude Code · Codex)입니다. 코드는 개인 레포 `koosco/ai-agent`에 있고, 이 디렉토리는 배포만 담당합니다. ArgoCD Application은 `argocd/apps/koovis.yaml`이며 namespace는 `koovis`입니다.

## 배포 흐름

```mermaid
flowchart LR
    A[koosco/ai-agent main push] --> B[deploy 워크플로<br/>test · build]
    B --> C[ghcr.io/koosco/koovis:sha7]
    B --> D[이 레포 deployment.yaml<br/>image 태그 커밋]
    D --> E[ArgoCD koovis sync]
    C --> E
```

- 이미지 태그는 `deployment.yaml`의 `image:` 한 줄만 갱신합니다.
- `replicas`는 0 또는 1만 씁니다. 같은 Discord 봇 토큰으로 두 프로세스가 뜨면 같은 메시지에 두 번 답합니다. 맥 등 다른 곳에서 같은 봇을 띄울 때는 먼저 0으로 내립니다.

## 구성

- `deployment.yaml` : PVC `koovis-home`(20Gi, `/home/koovis`)와 Deployment. 세션 · 메모리 · Claude/Codex 로그인 정보 · clone한 레포가 PVC에 남습니다. PVC는 `Prune=false,Delete=false`입니다.
- `networkpolicy.yaml` : 들어오는 연결은 모두 막고, 나가는 연결은 DNS, Traefik 4641(Grafana · Sprint), 인터넷만 허용합니다. 클러스터 내부(prod DB, 다른 파드, k8s API)로는 못 나갑니다.
- Service · Ingress는 없습니다. Discord는 아웃바운드 게이트웨이 연결입니다.

엔진이 권한 확인 없이 명령을 실행하므로 SA 토큰을 마운트하지 않고 위 NetworkPolicy로 범위를 좁힙니다. 다만 클러스터 관리자는 Secret을 읽고 파드에 exec할 수 있으므로, 토큰은 Koovis 전용으로 발급해 문제가 생기면 그것만 폐기합니다.

## Secret (git에 없음)

| Secret | 내용 | 만드는 법 |
|---|---|---|
| `koovis-env` | Discord 봇 토큰, 허용 사용자, GitHub PAT(`GH_TOKEN`), `CLAUDE_CODE_OAUTH_TOKEN`, `MONITOR_TOKEN` 등 | `secret.example.yaml`을 `secret.yaml`로 복사해 채우고 `kubectl apply` |
| `koovis-github-app` | PR 리뷰 봇 GitHub App 키(`github-app.pem`) | `kubectl -n koovis create secret generic koovis-github-app --from-file=github-app.pem` |
| `ghcr-pull` | 개인 GHCR 이미지 pull | `kubectl -n koovis create secret docker-registry ghcr-pull --docker-server=ghcr.io --docker-username=koosco --docker-password=<read:packages PAT>` |

`CLAUDE_CODE_OAUTH_TOKEN`은 맥에서 `claude setup-token`으로 발급합니다. Secret을 바꾼 뒤에는 `kubectl -n koovis rollout restart deploy/koovis`로 재시작합니다.

## 최초 배포 (PVC 부트스트랩)

엔진 작업 디렉토리는 이미지의 `/app`이라 CLAUDE.md와 스킬은 배포만으로 바뀝니다. PVC에는 알림 분석용 Team-Neki clone과 MCP 설정 등이 들어가며, 비어 있으면 그 기능이 동작하지 않습니다. 파드는 시작할 때마다 Team-Neki clone을 fast-forward 합니다. Codex는 쓰지 않습니다(`AGENT_BACKEND=claude`). `replicas: 0` 상태에서 같은 PVC를 붙인 임시 파드로 한 번 채웁니다.

1. 이 디렉토리를 main에 머지하고 `kubectl apply -f argocd/apps/koovis.yaml`. 위 Secret 세 개를 만듭니다.
2. 임시 파드를 띄웁니다.
   ```bash
   kubectl -n koovis run koovis-bootstrap --image=<deployment.yaml 의 image> --restart=Never \
     --overrides='{"spec":{"imagePullSecrets":[{"name":"ghcr-pull"}],"securityContext":{"runAsUser":1000,"fsGroup":1000},
       "containers":[{"name":"b","image":"<같은 image>","command":["sleep","infinity"],
       "envFrom":[{"secretRef":{"name":"koovis-env"}}],
       "volumeMounts":[{"name":"home","mountPath":"/home/koovis"}]}],
       "volumes":[{"name":"home","persistentVolumeClaim":{"claimName":"koovis-home"}}]}}'
   ```
3. 파드 안에서 채웁니다.
   - `gh auth setup-git`, `git config --global user.name/user.email`
   - 알림 분석 대상 Team-Neki 레포를 `~/team-neki/<레포>`에 clone (`ALERT_WORK_DIR`)
   - `~/.claude.json`의 `mcpServers`에 `grafana`(`/usr/local/bin/mcp-grafana`), `sprint`(`npx -y @neki-team/sprint-mcp@latest`)와 각 env
   - PR 리뷰가 쓰는 ponytail 플러그인 `~/.claude/plugins/cache/ponytail`을 맥에서 `kubectl cp`. neki-pr-review 스킬과 `SOUL.md`는 이미지에 들어 있고 시작 스크립트가 `~/.claude`에 링크합니다
   - 개인 메모리 `~/.koovis/memory`, 사용량 `~/.koovis/data/usage`를 맥에서 `kubectl cp` (세션 파일은 맥의 Claude 세션을 가리키므로 옮기지 않습니다)
4. `kubectl -n koovis delete pod koovis-bootstrap`, 맥의 Koovis를 끄고 `deployment.yaml`의 `replicas`를 1로 올리는 커밋을 main에 반영합니다.

## 대시보드

노드에서 port-forward를 열고 맥에서 SSH 터널로 붙습니다. 로그인 토큰은 `MONITOR_TOKEN`입니다.

```bash
# 노드
kubectl -n koovis port-forward deploy/koovis 3001:3001
# 맥
ssh -N -L 3001:localhost:3001 -p 2024 yapp@suitestudy.com   # → http://localhost:3001
```

## 로그 · 재시작

```bash
kubectl -n koovis logs deploy/koovis -f
kubectl -n koovis rollout restart deploy/koovis
```
