```bash
# 외부접근 가능한 kube-proxy 실행
kubectl proxy --address='0.0.0.0' --disable-filter=true

# 클러스터 설정내용 보기
kubectl config view

```
- reference
  - [공식 레퍼런스](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands)
  - [치트시트](https://kubernetes.io/ko/docs/reference/kubectl/cheatsheet/)