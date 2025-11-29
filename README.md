https://scrapbox.io/mrsekut-p/2025%2F11%2F29_Argo_WorkflowsのSynchronizationを試す

# Argo Workflows Trial

Argo Workflows のセマフォ機能を試すため

## セットアップ

```bash
devbox shell
devbox run kind-up # Kubernetes クラスタの作成
devbox run argo-install # Argo Workflows のインストール
```

## セマフォ機能を試す

```bash
kubectl apply -f default-sa-admin.yaml # default namespace の default SA に admin 権限を付ける例（学習・検証専用）
kubectl apply -f semaphore-configmap.yaml # セマフォの設定をするConfigMap
```

同時実行数を制限するセマフォ機能を試すには、複数のワークフローを同時に投入する

```bash
argo submit semaphore-workflow.yaml
argo submit semaphore-workflow.yaml
argo submit semaphore-workflow.yaml
argo submit semaphore-workflow.yaml
```

ワークフローの状態を確認：

```bash
argo list
```

セマフォの状態を確認：

```bash
kubectl get wf <workflow-name> -o json | jq '.status.synchronization.semaphore'
```

リアルタイムで監視：

```bash
watch -n 2 argo list
```

### ワークフローの削除

```bash
argo delete --all
```

## クリーンアップ

```bash
devbox run kind-down
```
