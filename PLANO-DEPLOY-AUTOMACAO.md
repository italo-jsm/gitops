# Ativação do n8n e OpenClaw

As duas aplicações são descobertas pelo Argo CD a partir de `bootstrap/` em
`main`. Ative o n8n primeiro e valide o seu armazenamento antes de ativar o
OpenClaw. A sincronização é automática quando os manifests chegam a `main`.

## Preparar o cluster

- Confirme que a StorageClass `local-path` está disponível e reserve pelo menos
  5 GiB para o n8n e 10 GiB para o OpenClaw. Confira o espaço real em disco,
  pois a solicitação do PVC local não equivale a uma cota de disco.
- Crie os namespaces `n8n` e `openclaw` para provisionar os Secrets antes da
  primeira sincronização. Use o fluxo existente de provisionamento de Secrets
  fora do Git.
- No PostgreSQL de `192.168.1.191:5432`, crie o banco `n8n` com um usuário
  exclusivo `n8n`, apto a executar as migrações no próprio banco. Valide o
  login a partir do cluster. Confirme a política de TLS do servidor antes de
  ativar o acesso. Se exigir TLS, configure o cliente com validação da CA.
- No namespace `n8n`, provisione o Secret `n8n-secrets` com as chaves
  `db-password` e `encryption-key`. Guarde a chave de criptografia junto com
  o plano de recuperação das credenciais.
- No namespace `openclaw`, provisione o Secret `openclaw-secrets` com a chave
  `gateway-token`, gerada aleatoriamente. O OpenClaw fica no nó
  `italo-ubuntu` porque o proxy de Ollama existente escuta em
  `10.42.0.1:11434` e restringe o acesso à sub-rede local de pods. Confirme a
  disponibilidade do modelo `nemotron-3.5-lightning:latest` a partir desse nó.

## Primeiro acesso

Em terminais separados, acompanhe os rollouts e abra os túneis locais.

```sh
kubectl -n n8n rollout status deployment/n8n --timeout=6m
kubectl -n openclaw rollout status deployment/openclaw --timeout=6m

kubectl -n n8n port-forward service/n8n 5678:5678
kubectl -n openclaw port-forward deployment/openclaw 18789:18789
```

Abra `http://localhost:5678` e crie a conta proprietária do n8n. Valide a
execução de um workflow e confirme que ele continua disponível depois de
recriar o pod. O acesso inicial do n8n pressupõe a aplicação da NetworkPolicy
pelo cluster. No OpenClaw, abra `http://127.0.0.1:18789`, autentique-se com o
token do Secret e confirme que o modelo local responde. Recrie o pod e confira
se a sessão permanece disponível.

Para receber webhooks externos futuramente, configure o Traefik e o certificado
no namespace do n8n, libere a origem do Traefik na NetworkPolicy e ajuste
`WEBHOOK_URL` e `N8N_PROXY_HOPS` ao caminho real. Restrinja a rota pública
aos endpoints de produção necessários.

## Backup e atualização

- Inclua o banco do n8n e o PVC do n8n no backup. Teste a restauração do banco
  com a mesma chave de criptografia.
- Para uma cópia consistente do PVC do OpenClaw, pare o gateway antes de
  copiar o estado e os dados de recuperação. Valide a restauração fora do
  ambiente ativo.
- O ConfigMap do OpenClaw inicializa a configuração no primeiro boot. Para
  mudar uma instalação existente, faça backup e aplique a mesma edição ao
  arquivo persistido com o gateway parado, mantendo o ConfigMap alinhado para
  novos volumes.
- Antes de reverter uma imagem, confira se ela lê o esquema e o estado gravados
  pela versão atual. Os PVCs têm proteção contra prune pelo Argo CD. Mantenha
  os namespaces e os backups ao desativar uma aplicação.
