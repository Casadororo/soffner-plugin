# soffner-plugin

Plugin pessoal de skills do [Claude Code](https://claude.com/claude-code). São os fluxos que eu
repito no dia a dia: assumir uma PR, entregar a PR para revisão,
transformar uma PR em vídeo, anunciar a entrega no Slack, escolher entre alternativas numa página
só, polir um texto e deixar uma sessão autônoma melhorar um escopo do produto.

As skills não são genéricas de propósito. Cada uma carrega as decisões e as armadilhas que já
custaram uma sessão perdida, escritas como regra em vez de conselho. Elas assumem `git`, `gh` e um
projeto com `CLAUDE.md`, e leem do projeto as convenções que variam (branch de integração, comando
de teste, como subir o server).

## Skills

| Skill | O que faz |
|-------|-----------|
| `dono` | Assume a propriedade de uma PR: resolve a PR, garante worktree com a branch dela (uma vaga do `bin/devslot` quando o repo tem o sistema e há vaga livre, senão uma worktree nova), sincroniza com o remoto, carrega o contexto e executa a tarefa opcional dentro dessa worktree. |
| `deliver` | Entrega a PR desta conversa para revisão: marca como ready for review, coloca a pessoa como revisora no GitHub e manda no Slack o pedido de review no seu formato (a frase pedindo, a lista com as PRs, mesmo que seja uma, e o contexto embaixo). Usa o que a conversa já sabe (qual PR, quem é a pessoa, o que a PR faz) e só busca o que falta. Nunca escolhe a PR numa lista. |
| `full-delivery` | Leva a PR desta conversa até o revisor numa tacada: se a base andou, começa pelo `/vdev:update-branch` (já em dia, pula), depois roda o `/vdev:run-manual-tests`, depois o `/vdev:super-review-gate`, depois o `pr-classify` do próprio repo (pulado quando o repo não tem) e depois o `deliver`, um atrás do outro, e só passa para o próximo quando o anterior volta limpo (`RODADA: LIMPA`, gate fechado, classificação feita; um `não` do `pr-classify` não para). Bug que um passo acha (um item do teste manual que falhou, por exemplo) é corrigido com teste e o passo roda de novo; só para em problema de arquitetura ou design, ou num passo que nem conseguiu rodar. O texto depois do comando diz para quem vai e o que pular: `/full-delivery nathan` faz tudo e manda para o Nathan; `/full-delivery nathan sem manual test` pula os testes manuais. |
| `changelog-deck` | O changelog periódico do deck no #arquitetura-v360. Acha o último que você postou lá e junta tudo o que entrou na `main` depois dele, sem data para digitar, e sai como anúncio, com o changelog PR a PR e os prints de `docs/` na thread. Salva o rascunho em `~/.cache/soffner-changelog/` e só posta depois do seu OK. Só o do deck: o do vdev é outra skill. |
| `changelog-vdev` | O changelog periódico do vdev no #arquitetura-v360. Acha o último que você postou lá e junta tudo o que mexeu em `plugins/vdev` e `docs/vdev` depois dele, numa mensagem só, por seção (mudanças, entrou e saiu, no forno, quem mexeu). Salva o rascunho em `~/.cache/soffner-changelog/` e só posta depois do seu OK. Só o do vdev: o do deck é outra skill. |
| `choose` | Uma página HTML para você escolher entre alternativas de uma vez: as opções em grupos (uma ou várias), cada uma com o print de verdade (ou antes e depois lado a lado, que as setas alternam na imagem ampliada) ou um trecho de código, de onde vem o dado e o esforço, uma nota por opção e uma no fim, e um botão que copia as escolhas para colar no chat. Confere o que copia antes de abrir no Chrome e trabalha em rodadas: a seguinte mostra como as peças escolhidas cabem juntas na tela. |
| `polish-text` | Revisa um texto que você escreveu (Slack, e-mail, comentário de PR) mantendo sua voz, corrigindo ortografia e sintaxe e tirando cara de LLM. Saída: o texto pronto e até três linhas de mudanças. |
| `demo` | Vídeo de demonstração de uma PR, sempre numa vaga do devslot que ocupa no início e solta no fim: planeja a rota, escreve cada cena como roteiro Playwright e ensaia sem câmera, filma tudo headless com cursor, capítulos e legendas desenhados na página, salva em `~/Videos` e publica no corpo da PR numa seção `### Demo` com um texto curto do que aparece. No fim apaga os arquivos de trabalho e derruba o servidor, sem perguntar. |
| `propose` | Pesquisa na web como os produtos conhecidos resolvem um tema, estuda o produto e o código onde ele cairia e mede quanto custa hoje (produção pelo Datadog e, quando a escolha depende disso, um benchmark local) e entrega uma proposta num HTML local, a partir do template da skill: abre com três números medidos e os passos com o ganho de cada um, e segue com como os outros fazem, onde estamos hoje, o desafio específico do contexto, opções comparadas, o desenho recomendado, plano em fases, riscos e fontes. Texto curto e direto, com código e `arquivo:linha` só nas partes recolhidas. Abre no Chrome. Quando você escolhe a opção, fecha na hora as dúvidas que são suas e, se você passar um board do aboard, quebra a opção escolhida num subboard com o mínimo de cards, já com as dependências entre eles e no todo, e o prompt derivado do board pai. Não escreve código do produto. |
| `ship-unattended` | Leva uma demanda grande do V360 até uma PR (para a `release-candidate-biweekly`, salvo outra base) sem ninguém olhando, pelo `/vdev:v360-build` numa vaga do devslot e sem a pausa das suposições. A mudança é só aditiva: o que funciona hoje continua igual, nada é depreciado nem migrado, e o caminho novo só liga por uma setting que nasce desligada, para teste. Sai com 100% do diff coberto, benchmark contra o caminho de hoje e, quando tem LLM no meio (o Assis), a qualidade medida contra a de hoje. Nunca para para perguntar: o que decidiu sozinha vira Premissa na PR e o que dependia de você vira Lacuna. Os crons do `resume-after-limit` retomam o trabalho de um arquivo de estado depois de cada reset do limite de uso. |
| `resume-after-limit` | Faz o trabalho da sessão sobreviver ao limite de uso: agenda um cron da sessão em cada próximo reset (o de 5 h e o semanal, e o primeiro que acontecer retoma o trabalho de onde parou) e apaga os crons quando o trabalho acaba antes. O horário do reset vem do `rate_limits` que o Claude Code entrega à status line, salvo em `~/.cache/claude-rate-limits.json`; sem isso, cai num cron de hora em hora. |
| `delegate-gemini` | Passa um pedaço bem delimitado do trabalho para o Gemini 4 Argon pelo CLI do Antigravity (`agy`), em background: segunda opinião num diff, busca ou inventário no código, resumo de log ou de dados grandes. Leitura em `--mode plan`; tarefa que roda comando ou edita só numa worktree descartável, nunca com push ou escrita no GitHub. O Opus confere tudo o que volta, refaz a classificação de severidade e reporta os tokens gastos. |

## Instalação

O repo é o próprio marketplace, então não tem clone manual nem submódulo:

```bash
claude plugin marketplace add Casadororo/soffner-plugin
claude plugin install soffner@soffner-plugin
```

O Claude Code clona sozinho dentro de `~/.claude/plugins/` e carrega o plugin na sessão seguinte.

As skills são invocadas com o prefixo do plugin:

```
/soffner:dono <pr>
```

## Atualização

```bash
claude plugin marketplace update soffner-plugin
claude plugin update soffner
```

O Claude Code também refaz esse fetch por conta própria de tempos em tempos, então na prática um
push na `main` chega às máquinas sem ninguém rodar nada. O comando acima serve para quando você
quer a versão nova agora. Em qualquer dos casos a sessão precisa reiniciar para aplicar.

## Desenvolvimento local

Instalado pelo marketplace, mexer numa skill exige commit e push. Para o ciclo curto, carregue por
symlink em vez de instalar:

```bash
git clone https://github.com/Casadororo/soffner-plugin.git
ln -s "$PWD/soffner-plugin" ~/.claude/skills/soffner
```

Assim o plugin carrega como `soffner@skills-dir` e o arquivo editado vale na sessão seguinte
(`/reload-plugins` para valer na sessão atual). **Não deixe os dois caminhos ativos na mesma
máquina**: as mesmas skills apareceriam duas vezes, uma por origem.

## Dependências externas

Nenhuma skill instala nada no sistema; as que usam Playwright baixam o pacote para um cache do usuário. O que cada grupo espera encontrar:

| Skill | Precisa de |
|-------|-----------|
| `dono` | `git`, `gh` autenticado |
| `deliver` | `gh` autenticado e o conector do Slack |
| `full-delivery` | o plugin `vdev` instalado e o que o `deliver` pede; o `pr-classify` é opcional, do repo da PR |
| `changelog-deck` | `git`, `gh` autenticado, o conector do Slack, o clone do `deck` em `~/Documents/Github/` e, para a imagem do anúncio, `python3` com o Pillow |
| `changelog-vdev` | `git`, `gh` autenticado, o conector do Slack e o clone do `v360-agents` em `~/Documents/Github/` |
| `choose` | `python3` e o Google Chrome |
| `demo` | `gh` autenticado, `node`, `ffmpeg` no PATH e o Google Chrome instalado. Na primeira execução instala o Playwright fixado em `~/.cache/soffner-demo` (sem baixar navegador: usa o Chrome da máquina). Um repo com `bin/devslot` e uma vaga livre |
| `propose` | o Google Chrome; para os números de produção, o conector do Datadog; para o subboard, o conector do aboard |
| `ship-unattended` | o plugin `vdev` instalado, `gh` autenticado, o clone do `v360` com `bin/devslot` e uma vaga livre, e uma sessão que fica de pé (background, em modo que não pede permissão); para medir o Assis, as chaves que a bateria ou o `bin/vassis-eval` pedem |
| `resume-after-limit` | conta Pro ou Max, `jq`, GNU `date` e a status line salvando o `rate_limits` (a linha está na skill); a sessão aberta até o reset |
| `delegate-gemini` | o `agy` em `~/.local/bin/` logado com acesso ao projeto GCP `v360-gemini-enterprise`, `git` e `jq` |

## Convenções

Skill é escrita em inglês, incluindo descrição, instruções e prompts de subagent. A exceção é o
conteúdo que a skill publica num destino pt-BR, como corpo de PR e review no GitHub. Regra
completa, com o porquê, em [CLAUDE.md](CLAUDE.md).

## Adicionar skill nova

```bash
mkdir -p skills/<nome>
$EDITOR skills/<nome>/SKILL.md
claude plugin validate .
```

Duas armadilhas de frontmatter que o `validate` pega e que passam batido no olho:

- `": "` no meio da `description` sem quotes quebra o YAML, e a skill carrega com metadata vazia,
  silenciosamente.
- `name` tem que casar com o nome do diretório.

## Licença

MIT. Ver [LICENSE](LICENSE).
