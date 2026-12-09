# Stop Check

Calculadora de exposição para diretores de fotografia. Na locação, o fundo pede um ND e o rosto fica exposto com outro: o app calcula quantos lux faltam no rosto e mostra que fixture, modificador, dimmer, ângulo e distância repõem essa diferença.

- Página única (`index.html`), sem build, sem backend e sem banco.
- Fotometria oficial das linhas Aputure LS, STORM (incluindo XT26 e XT52) e NOVA e amaran (incluindo Halo e Ray), com link para a ficha de cada luz.
- As luzes próprias e os ajustes ficam no `localStorage` do navegador.

## Como a conta funciona

1. Ponto sem ND: `E = K × N² ÷ (t × ISO)`. O K traduz o critério de "rosto bem exposto" em lux:
   - 250: pele natural, como expõe um fotômetro incidente (padrão);
   - 125: a própria pele no cinza médio (spot ou false color), cerca de 1 stop mais escura;
   - calibrado: teste com uma luz do acervo a uma distância conhecida, `K = lux × t × ISO ÷ (N² × 2^ND)`.
2. Alvo no rosto: `E × 2^(ND do fundo)`.
3. Ambiente no rosto: `E × 2^(ND do rosto)`, ou o lux medido.
4. Falta: alvo − ambiente.
5. Luz: entre as distâncias medidas pelo fabricante, interpola `lux × d²` em escala log-log; depois da última, aplica o inverso do quadrado. Difusão, gel (perda em stops), ângulo (cosseno) e dimmer multiplicam o resultado.
6. Softbox (60, 90, 150 cm) e balão (90, 120 cm) genéricos, em todas as cabeças com dado sem acessório (menos os painéis NOVA), são estimados, e o app os marca assim:
   - `I` = intensidade da luz nua de longe (`lux × d²` no ponto mais distante da ficha);
   - softbox: `E = τ × I ÷ (d² + Re²)`, com `d` medido da frente do softbox e `Re = 1,3 × raio`;
     - com difusão interna e frontal, `τ = 0,48`; só com a frontal, `τ = 0,70` (Light Dome 150 com a difusão de 1,5 stop); margem de ±⅓ stop;
     - com colmeia: não há ficha oficial. O app desconta ½ stop no eixo (`τ × 0,7`) e, de perto, conta só a parte do softbox que a colmeia deixa chegar ao rosto: `E = τ × I × (rv/Re)² ÷ (d² + rv²)`, com `rv = mín(Re; d × tan 30°)` (a colmeia de 45° corta aos poucos; 30° é onde a luz praticamente zera); margem de ±½ stop;
   - balão com a saia aberta: `E = 0,13 × I ÷ (d + raio)²`, com `d` medido da superfície; margem de ±½ stop;
   - calibração: Light Dome 150 + LS 600x Pro (perto e longe), Light Dome 90 + Halo, Octa Dome 90 + Ray e Lantern 30 + STORM 80c, todos de ficha oficial. O tamanho do softbox não muda a luz de longe, só suaviza a queda de perto.

## Vista de lado

Mostra a pessoa, a luz no tripé e o facho, com a distância arrastável. A abertura vem do ângulo de meia potência publicado pelo fabricante: na borda, a luz está 1 stop abaixo do centro.
- Diâmetro coberto: `2 × d × tan(ângulo ÷ 2)`, mais o tamanho do softbox, quando há.
- Quando a página do produto não traz o ângulo, vale o que está no nome do modificador (ex.: "Refletor 30°"). Sem nenhum dos dois, o app avisa que o ângulo não foi publicado.
- Softbox estimado: 120°, o de uma superfície difusa. Com colmeia, 45°, o da colmeia do Light Dome 150. Balão: ilumina para todos os lados.

## Rodar local

Abrir `index.html` no navegador. Não precisa de servidor.

## Produção: `stopcheck.nuncafilmes.com`

Mesma VM Oracle do ERP e do SmartMap (`167.126.3.17`). O Nginx só serve o `index.html`. Acesso público, sem login.

### Instalação (uma vez)

1. **DNS (Cloudflare):** registro `A`, nome `stopcheck`, conteúdo `167.126.3.17`, proxy ON.
2. **Código na VM:**
   ```bash
   cd ~
   git clone https://github.com/lecobf/stop-check.git stop-check
   ```
   Repositório privado: o `git clone` pede autenticação (token do GitHub ou chave de deploy).
3. **Permissão de leitura para o Nginx** (a pasta home precisa permitir passagem; o SmartMap já usa o mesmo esquema):
   ```bash
   chmod o+x /home/ubuntu
   chmod o+rx /home/ubuntu/stop-check
   chmod o+r /home/ubuntu/stop-check/index.html
   ```
4. **Nginx:**
   ```bash
   sudo cp ~/stop-check/deploy/nginx/stopcheck.nuncafilmes.com.conf /etc/nginx/sites-available/stopcheck.nuncafilmes.com
   sudo ln -s /etc/nginx/sites-available/stopcheck.nuncafilmes.com /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl reload nginx
   ```
5. Conferir que o ERP e o SmartMap continuam no ar.

### Atualizar

```bash
cd ~/stop-check
git pull
```

Não precisa reiniciar nada: o Nginx serve o arquivo novo na hora.
