# Stop Check

Calculadora de exposição para diretores de fotografia. Você informa o ND que vai na câmera e quantos stops faltam no rosto: o app calcula quantos lux faltam e mostra que fixture, modificador, dimmer, ângulo e distância põem o rosto no ponto sem estourar o fundo.

- Página única (`index.html`), sem build, sem backend e sem banco.
- Fotometria oficial das linhas Aputure LS, STORM (incluindo XT26 e XT52) e NOVA e amaran (incluindo Halo e Ray), com link para a ficha de cada luz.
- As luzes próprias e os ajustes ficam no `localStorage` do navegador.

## Como a conta funciona

1. Ponto sem ND: `E = K × N² ÷ (t × ISO)`. K = 250 é o padrão dos fotômetros incidentes; o usuário pode mudar.
2. Alvo no rosto: `E × 2^(ND na câmera)`.
3. Ambiente no rosto: `alvo ÷ 2^(stops que a luz precisa somar)`.
4. Falta: alvo − ambiente.
5. Luz: entre as distâncias medidas pelo fabricante, interpola `lux × d²` em escala log-log; depois da última, aplica o inverso do quadrado. Difusão, gel (perda em stops), ângulo (cosseno) e dimmer multiplicam o resultado.
6. Softbox (60, 90, 150 cm) e balão (90, 120 cm) genéricos, em todas as cabeças (menos os painéis NOVA), são estimados, e o app os marca assim:
   - dentro do softbox entra **toda** a luz da cabeça, não só o centro do facho. A referência é a luz total `F`, tirada de uma medição da ficha com ângulo conhecido: `F = lux × d² × 2 ÷ (n + 1)`, com `n = ln 0,5 ÷ ln cos(θ/2)` e `θ` o ângulo de meia potência. Vale a medição sem acessório; sem ângulo publicado para ela, a mediana dos refletores de 40° ou mais (os estreitos subestimam); lentes só se não houver outra. Sem ângulo nenhum na ficha (LS 300x), o app supõe 105° sem acessório e aumenta a margem;
   - softbox: `E = τ × F ÷ (d² + Re²)`, com `d` medido da frente do softbox e `Re = 1,3 × raio`;
     - `τ = 0,92` com difusão interna, calibrado nas fichas oficiais do Light Dome 40 + STORM 80c, Light Dome 90 + Halo, Octa Dome 90 + Ray e Light Dome 150 + LS 600x Pro (todas dentro de ±⅕ de stop); sem a difusão interna, `τ × 1,4` (+½ stop, estimativa); margem de ±⅓ stop;
     - com colmeia: não há ficha oficial. O app desconta ½ stop no eixo (`τ × 0,7`) e, de perto, conta só a parte do softbox que a colmeia deixa chegar ao rosto: `E = τ × F × (rv/Re)² ÷ (d² + rv²)`, com `rv = mín(Re; d × tan 30°)`; margem de ±½ stop;
   - balão com a saia aberta: `E = 0,5 × F ÷ (d + raio)²`, com `d` medido da superfície (Lantern 30 + STORM 80c); margem de ±½ stop.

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
