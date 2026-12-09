# CLAUDE.md — Stop Check

## O que é

Calculadora de exposição para diretores de fotografia, pensada para luz natural: o usuário informa o ND que vai na câmera e quantos stops a luz precisa somar no rosto, e o app mostra que fixture, modificador, dimmer, ângulo e distância repõem a luz que falta. Uso pessoal do Leco; ideia de virar app de iPhone se o conceito funcionar.

## Código

- `index.html`: o app inteiro (HTML, CSS e JavaScript num arquivo só, sem build).
  - `OFFICIAL`: acervo com a fotometria oficial (lux por distância, 5600K e 3200K quando há). Cada luz tem `src` com o link da ficha. Valores da ficha que parecem erro de digitação são omitidos e anotados em `note`.
  - `kAt`/`luxAt`: interpolação log-log de `lux × d²` entre as distâncias medidas; fora da faixa, inverso do quadrado.
  - `mods(f)`: modificadores da ficha + softbox 60/90/150 e balão 90/120 estimados (`EST`, `ESTK`), gerados da luz total da cabeça (`fluxOf`: medições da ficha com ângulo de facho conhecido, convertidas para luz total; exceto NOVA). Marcados com `est` e margem (`u`, em stops). Usar sempre `mods(f)` para a lista completa e `f.mods` para o que é da ficha (editor, acervo).
  - `BEAM`/`beamOf`: ângulo do facho (meia potência) por fixture e modificador, das páginas oficiais; senão, o ângulo do nome do modificador. `drawSide` desenha a vista de lado, que pode ser arrastada para mudar a distância.
  - `Kef`: constante K do campo da Câmera (padrão 250, o dos fotômetros incidentes). A conta em stops não depende do K; ele só converte para lux.
  - `calc`: alvo = ponto sem ND × 2^(ND na câmera); ambiente = alvo ÷ 2^(stops que faltam, em terços: `S.gap`); falta = alvo − ambiente.
  - Luzes próprias do usuário e estado da tela: `localStorage`, chave `stopcheck.v3`. Ao mudar o formato, migrar o que já estiver salvo.
- `deploy/nginx/`: modelo do server block.

## Produção

- VM Oracle compartilhada com o ERP e o SmartMap (`ubuntu@167.126.3.17`, ~956 MB de RAM, sem swap). Ver o CLAUDE.md do SmartMap para os cuidados com a VM.
- Pasta `/home/ubuntu/stop-check`, servida pelo Nginx como arquivo estático (`stopcheck.nuncafilmes.com`). Atualizar = `git pull`.
- Acesso público, sem login (decisão do Leco).

## Regras

- Respostas em português, passo a passo; na VM, um comando por vez.
- Antes de mexer em Nginx ou DNS: mostrar o estado atual, explicar, `sudo nginx -t`, aplicar e confirmar que ERP e SmartMap seguem no ar.
- Trabalhar numa branch e abrir PR; o Leco faz o merge.
- Fotometria: só número de ficha oficial, com link. Nunca estimar valor de fabricante. A única estimativa é a dos softboxes e balões genéricos, sempre marcada como estimada e com a margem de erro.
