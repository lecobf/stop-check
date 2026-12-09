# Stop Check

Calculadora de exposição para diretores de fotografia. Na locação, o fundo pede um ND e o rosto fica exposto com outro: o app calcula quantos lux faltam no rosto e mostra que fixture, modificador, dimmer, ângulo e distância repõem essa diferença.

- Página única (`index.html`), sem build, sem backend e sem banco.
- Fotometria oficial das linhas Aputure LS, STORM e NOVA e amaran (incluindo Halo e Ray), com link para a ficha de cada luz.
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
