# Post mortem INC-5279: Página de status presa no passado

> Exercício de **Day 7** do treinamento *Descomplicando o Docker* (LINUXtips / plataforma MESA).
> **Cenário fictício de treinamento**: nenhum sistema, empresa ou cliente real foi afetado.

| | |
|---|---|
| Resultado da revisão | Aprovado na revisão da plataforma |
| MTTR (medido pela plataforma) | 4 min 31 s |
| Formato | post mortem sem culpados, 8 seções |

## Resumo

Desde a padronização de manifestos PLAT-882, aplicada hoje cedo, a página de status pública ficou presa no passado: com o PIX degradado desde 10:41 e o ConfigMap componentes já dizendo pix=degradado, ela seguia mostrando "Todos os sistemas operacionais" e "Atualizado em 14/09". O commit moveu o volume pagina para /data/pagina nos dois containers, mas o container web continuou servindo o diretório padrão /srv/www da imagem, que tem uma página estática antiga. Corrigido definindo WEB_ROOT=/data/pagina no web, no manifesto.

## Impacto

Clientes que consultaram a página de status pública desde a aplicação do PLAT-882 viram informação falsa: todos os sistemas operacionais, quando o PIX estava degradado desde 10:41, com data de 14/09. Isso gerou reclamações no suporte e perda de confiança na comunicação de incidentes. O serviço em si ficou de pé (pods Running e Ready); o problema foi de conteúdo, não de disponibilidade.

## Detecção

Detectado por reclamações de clientes ao suporte, não por monitoração: os pods estavam Running e Ready, sem restart, porque a readinessProbe /saude só verifica se o web responde, não se a página é recente. Um rollout restart feito antes não mudou nada, o que indicava problema de configuração e não de estado do pod. Não havia alerta para a idade do conteúdo da página.

## Linha do tempo

- **15:38:33** — assumi o incidente
- **15:41:58** — `$ clear; cd /root/deploy-plataforma && git log --oneline | head -5 && ls -R | head -20 && git show --stat HEAD | head -20; kubectl get deploy,pods,cm` → Olhei o git log dos manifests e os objetos do namespace: o commit PLAT-882 de hoje mudou só statuspage/deployment.yaml; deployment 2/2, pods Running e Ready sem restart e ConfigMap componentes presente.
- **15:42:05** — `$ clear; git show HEAD -- statuspage/deployment.yaml | sed -n '12,60p'` → O diff do commit mostrou o mountPath do volume pagina mudando de /saida e /srv/www para /data/pagina nos dois containers e SAIDA_DIR=/data/pagina só no coletor; nada mudou na configuração do web.
- **15:42:15** — `$ clear; P=$(kubectl get pod -o name | head -1); kubectl exec $P -c web -- sh -c 'env | grep -iv kube; ls /srv/www /data/pagina; cat /proc/1/cmdline | tr "\0" " "; echo; ls /app /etc 2>/dev/null | head -30'; kubectl exec $P -c coletor -- sh -c 'cat /proc/1/cmdline | tr "\0" " "; echo; env | grep -i -E…` → Inspecionei os containers do pod: existe index.html tanto em /srv/www (da imagem) quanto em /data/pagina (volume); o coletor grava em SAIDA_DIR=/data/pagina e o web roda /app/web.sh.
- **15:42:23** — `$ clear; kubectl exec $P -c web -- sh -c 'cat /app/web.sh /app/http.sh | head -40'` → Li /app/web.sh: o web serve $WEB_ROOT/index.html com padrão /srv/www. Confirmou a causa: depois do PLAT-882 o volume foi para /data/pagina, mas o web continuou lendo /srv/www.
- **15:42:34** — `$ clear; sed -i '/statuspage-web:2.3.0/{n;a\ env:\n - name: WEB_ROOT\n value: /data/pagina}' statuspage/deployment.yaml && git diff && kubectl apply -f statuspage/ && kubectl rollout status deploy/statuspage --timeout=90s && …` → Primeira tentativa de editar o manifesto falhou por erro de sintaxe no sed (unmatched {); nada foi alterado nem aplicado.
- **15:42:50** — `$ clear; sed -i -e '/statuspage-web:2.3.0/{n' -e 'a\ env:\n - name: WEB_ROOT\n value: /data/pagina' -e '}' statuspage/deployment.yaml && git diff && kubectl apply -f statuspage/ && kubectl rollout status deploy/statuspage --timeout=90s && …` → Adicionei env WEB_ROOT=/data/pagina ao container web, apliquei o manifesto e esperei o rollout: a página servida passou a mostrar pix: degradado e Atualizado em 03/12/2026 18:43:01 UTC.
- **15:43:18** — `$ clear; git -c user.name=plantao -c user.email=plantao@interno.local commit -qam 'INC-5279: web serve WEB_ROOT=/data/pagina, alinhado ao mountPath do PLAT-882' && git log --oneline | head -2` → Fiz commit da correção no repositório de manifests (bb675c5), para que o conserto fique no manifesto versionado e não seja revertido no próximo apply.
- **10:41** — Cenário: PIX passa a degradado e o ConfigMap componentes registra pix=degradado, mas a página pública segue com "Todos os sistemas operacionais" e data de 14/09.
- **15:43:23** — conserto confirmado pelo servidor

## Causa raiz

O commit 0f81d3c (PLAT-882, guia de plataforma v4) trocou o mountPath do volume pagina para /data/pagina nos dois containers e ajustou SAIDA_DIR do coletor, mas não ajustou o web. O script /app/web.sh da imagem statuspage-web:2.3.0 serve WEB_ROOT, com padrão /srv/www. Antes, o volume era montado em /srv/www e sobrepunha esse diretório; depois da mudança, /srv/www voltou a ser o diretório da própria imagem, com um index.html estático de 14/09, enquanto o coletor gravava a página atual em /data/pagina, que o web não lia. O lint de manifests passou porque o YAML era válido; nada conferia o contrato entre o volume e a variável do web.

## Resolução

Mantive a padronização do PLAT-882 e as imagens 2.3.0 homologadas, sem hostPath: no statuspage/deployment.yaml do repositório /root/deploy-plataforma adicionei ao container web env WEB_ROOT=/data/pagina, o mesmo caminho onde o coletor grava (SAIDA_DIR). Apliquei com kubectl apply -f statuspage/, aguardei kubectl rollout status (rollout concluído) e validei de dentro do pod com GET / na porta 8080: a página mostrou "1 componente(s) com problema", pix: degradado, e "Atualizado em 03/12/2026 18:43:01 UTC". Fiz commit da correção no git dos manifests e o servidor confirmou o conserto.

## O que ajudou e o que atrapalhou

Ajudou: o git log/git show do commit PLAT-882 mostrando exatamente o que mudou no deployment, e inspecionar o pod (ls de /srv/www e /data/pagina, cmdline e o /app/web.sh com WEB_ROOT padrão /srv/www), o que provou que o web lia o diretório errado. Atrapalhou: pods Ready e sem restart passavam a impressão de saúde, o rollout restart parecia uma ação válida mas recriava o mesmo erro, e a imagem trazer um index.html antigo em /srv/www escondia a falha em vez de dar 404.

## Ações para não repetir

1) Time de plataforma, 2 semanas: validação no CI que, para cada volume com mountPath alterado, exige revisão das variáveis de diretório dos containers que o usam (ex.: WEB_ROOT, SAIDA_DIR). 2) Dono do statuspage, 1 semana: readinessProbe ou alerta que falhe se a página tiver mais de 5 minutos. 3) Dono da imagem web, próxima release: remover o index.html embutido em /srv/www para que diretório errado resulte em 404 visível. 4) Plataforma: atualizar o guia v4 com o checklist de variáveis ligadas a caminhos.
