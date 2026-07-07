# Landing Page — Método Bellus (Dra. Cindy Proni)

Curso high-ticket de harmonização orofacial (Toxina Botulínica + Preenchedores),
público B2B (profissionais da saúde), venda por WhatsApp — feita para **rodar
tráfego no Google Ads sem cair em política**.

## 📁 O que tem nesta pasta

| Arquivo | O que é |
|---|---|
| `index.html` | A landing page principal (autossuficiente — foto embutida) |
| `politica-de-privacidade.html` | Exigida pelo Google Ads |
| `termos-de-uso.html` | Reforça compliance (público habilitado + sem garantia) |
| `index-ghl.html` | **Versão pro GoHighLevel** — foto embutida (cola e funciona, sem subir imagem) |
| `assets/cindy.jpg` | Foto otimizada (~37KB) — já embutida no HTML; útil só se for subir na Media do GHL |
| `assets/cindy.png` | Foto original (backup) |

WhatsApp usado: **(17) 99278-8851** → `wa.me/5517992788851` (com mensagem pré-preenchida).

## 🎯 Como os botões funcionam (CTA)

Estratégia: **formulário de aplicação = ação principal · WhatsApp = secundário.**

- Botões **"Aplicar para uma vaga" / "Quero uma vaga" / "Quero garantir minha vaga"**
  → abrem um **popup** com o formulário do GHL (fundo da página com **blur**).
- **WhatsApp** aparece como link discreto no hero, dentro/abaixo do popup e no
  **botão flutuante** verde → pra quem prefere falar na hora.

### 🪟 O formulário abre em POPUP (com blur no fundo)
Ao clicar em qualquer botão de aplicação, abre um **modal elegante** com o
formulário do GHL dentro, e a página atrás fica **desfocada**. Fecha com o
**X**, tecla **ESC** ou clicando fora. Já está pronto — só falta plugar o
**ID do seu formulário GHL**.

**Como pegar o embed no GHL e colar aqui:**
1. No GHL: **Sites → Forms →** seu formulário **→ Integrate / Incorporar →**
   tipo **"Inline"**, e copie a URL do `<iframe>`
   (`https://api.leadconnectorhq.com/widget/form/XXXXXXXX`).
2. No HTML, procure por **`SEU_FORM_ID`** (no bloco marcado
   `🪟 POPUP DE APLICAÇÃO`) e troque pelo ID do seu form.
3. Pronto. O `<script src="…/form_embed.js">` que faz o form funcionar e ajustar
   a altura **já está incluído** — não precisa adicionar nada.
4. No GHL, ligue a **automação** do form: ao enviar → cria contato + tag
   "Aplicação Bellus" + dispara WhatsApp/e-mail. (A vantagem do CRM.)

> ⚠️ A **conversão principal (envio do form)** acontece DENTRO do iframe
> (domínio do GHL) — marque essa conversão **no próprio GHL/GTM** (gatilho
> "Envio de formulário"). A página dispara `aplicar_popup_aberto` no dataLayer
> quando o popup abre: ótimo sinal de intenção p/ otimização e retargeting.

---

## 📊 RASTREAMENTO — o que já está pronto e o que você troca

A página já vem preparada para **GTM, GA4, Google Ads e Meta Pixel (comum + CAPI
server-side)**. O evento de conversão é o **clique no WhatsApp** (é onde a venda
acontece neste funil) — já está funcionando e testado.

### ✅ O jeito recomendado (otimizado): só GTM na página
Instale **apenas o Google Tag Manager** e configure GA4 / Google Ads / Meta lá
dentro. Evita disparo duplicado e é o único caminho pro server-side.

1. No `<head>` do HTML, procure **`GTM-XXXXXXX`** e troque pelo seu ID do GTM
   (aparece em **2 lugares**: o script no `<head>` e o `<noscript>` após o `<body>`).
2. Dentro do GTM, crie **acionadores de Evento personalizado** para os 2 eventos
   que a página já envia pro dataLayer:

   | Evento | Quando dispara | Papel |
   |---|---|---|
   | **Envio do form no GHL** | envio do formulário (dentro do iframe) | 🎯 conversão PRINCIPAL — configure no GHL/GTM ("Envio de formulário") |
   | **`aplicar_popup_aberto`** | abertura do popup de aplicação | micro-conversão / intenção (público de retargeting) |
   | **`whatsapp_lead`** | clique em qualquer botão de WhatsApp | conversão secundária |

3. Ligue as **tags** nesses acionadores:
   - GA4 → evento `generate_lead` (no envio do form) e um evento de engajamento no popup
   - Google Ads → conversão (cole seu ID/rótulo `AW-...`) no envio do form
   - Meta → evento `Lead`
4. Os eventos da página (`aplicar_popup_aberto`, `whatsapp_lead`) vêm com dados
   úteis: o `whatsapp_lead` traz `cta_origem` (qual botão). Para dedupe da CAPI
   no envio do form, use o `event_id` gerado pelo GHL/CAPI.

> ⚠️ Como o form vive no **iframe do GHL**, a página não "vê" o envio — por isso
> a conversão principal é marcada **dentro do GHL/GTM**. A LP cuida dos sinais de
> intenção (abriu popup, clicou no WhatsApp).

### 🔁 Meta server-side (CAPI) — já está "dedupe-ready"
Cada clique gera um **`lead_event_id` único**. Configure sua CAPI / GTM Server
para enviar o evento `Lead` com **esse mesmo ID** (`event_id`). O Meta deduplica
navegador × servidor sozinho. O Pixel do navegador já manda o `eventID` junto.

### 🧩 Alternativa: instalar direto, SEM GTM
No `<head>` há blocos **comentados** (itens 2, 3 e 4) para GA4, Google Ads e
Meta Pixel. Descomente (tire o `<!--` e `-->`), troque os IDs
(`G-XXXXXXXXXX`, `AW-XXXXXXXXX`, `SEU_PIXEL_ID`) e, no script do fim do HTML,
descomente a linha do Google Ads (`send_to:'AW-.../...'`).

### 🟩 No GoHighLevel
Prefira colocar o **GTM no campo nativo** do GHL: *Sites/Funnels → Settings →
Tracking Code* — **Head** (o script) e **Body** (o `<noscript>`). Aí você pode
até remover o GTM de dentro do HTML colado, pra não duplicar. O script de
conversão (dataLayer) pode ficar no HTML normalmente.

---

## ✏️ ONDE TROCAR OS DADOS (procure por estes termos no HTML)

Todos os pontos editáveis estão marcados com **`⚙️ EDITAR`** ou **`XXX`** no código.

| Dado | Procure por | Quantos lugares | Observação |
|---|---|---|---|
| **Telefone / WhatsApp** | `5517992788851` | 7 (botões + flutuante + rodapé) | Use *Localizar e Substituir* (Ctrl+H): troque `5517992788851` de uma vez. Troque também o texto visível `(17) 99278-8851` no rodapé. |
| **Instagram** | `dracindyproni` | 3 | link + rodapé |
| **CNPJ / Razão social** | `RAZÃO SOCIAL` / `CNPJ [00.000` | 1 (rodapé) | Recomendado preencher — ajuda na aprovação do Google |
| **Endereço do evento** | `[Rua, nº` | 1 (rodapé) | Endereço completo do local da imersão |
| **Data da turma** | `13 a 18 de julho` | 1 (hero) | Data da próxima edição (o FAQ não fixa data de propósito) |
| **Formulário GHL (popup)** | `SEU_FORM_ID` | 1 (iframe do popup) | Troque pelo ID do seu form no GHL |
| **ID do GTM** | `GTM-XXXXXXX` | 3 (script + noscript + comentário) | |
| **GA4 / Google Ads / Pixel** | `XXXXXXXXXX` / `SEU_PIXEL_ID` | blocos comentados no head | Só se instalar sem GTM |

> Nas páginas `politica-de-privacidade.html` e `termos-de-uso.html` o WhatsApp e
> o Instagram também aparecem — procure `5517992788851` nelas também. Vale
> adicionar o CNPJ no rodapé dessas duas para compliance completo.

> ⚠️ **Depois de editar o `index.html`**, se você usa o GHL, me peça pra
> **regerar o `index-ghl.html`** (ele é gerado a partir do index) — ou refaça a
> troca de dados também no arquivo `-ghl`.

---

## 🚀 OPÇÃO A — Subir como página independente ⭐ RECOMENDADA

> **Esta é a forma certa de publicar esta LP.** O funil do GHL é feito pros blocos
> nativos dele — HTML inteiro no Custom Code briga com o container e às vezes o
> GHL até remove os `<script>`. Hospedando como página própria, ela roda perfeita,
> full-width e rápida — e **o formulário do GHL continua dentro dela** (via o
> popup/iframe), então os leads seguem caindo no CRM do GHL normalmente.

Use o arquivo **`index.html`** (não o `-ghl`).

1. Entre em **[app.netlify.com/drop](https://app.netlify.com/drop)** (ou Vercel).
2. Arraste a pasta `04_landing-pages` inteira pra janela.
3. Pronto — sai um link tipo `metodo-bellus.netlify.app`. Teste.
4. **Aponte um subdomínio** (ex: `curso.dracindyproni.com.br`):
   - Netlify → *Domain settings → Add a domain* → digite o subdomínio;
   - no painel de DNS do domínio, crie um registro **CNAME** do subdomínio
     apontando para o host que a Netlify indicar (algo como `xxxx.netlify.app`);
   - a Netlify emite o **SSL (https)** sozinho em alguns minutos.

> Dica p/ Google Ads: use o subdomínio próprio (não o `.netlify.app`) — passa
> mais confiança na revisão. E os leads do form continuam no GHL (é o iframe).

**Antes de rodar anúncio, preencha:** o `SEU_FORM_ID` (popup), os IDs de
rastreamento (`GTM-XXXXXXX` etc.) e os dados do rodapé (CNPJ, endereço). Tudo
está mapeado nas seções acima.

---

## 🟦 OPÇÃO B — Colocar dentro do site WordPress dela

O site `dracindyproni.com.br/cindy-curso/` parece WordPress. Duas formas:

### B1) Página HTML pura (recomendado — mantém o design 100%)
1. Suba os arquivos via **FTP / Gerenciador de Arquivos da hospedagem** para uma
   subpasta, ex: `/public_html/metodo-bellus/`.
2. Suba junto a pasta `assets/` (a foto).
3. A página fica em `dracindyproni.com.br/metodo-bellus/`.
4. Nos anúncios, use essa URL como destino.

### B2) Dentro de uma página do WordPress (via bloco HTML)
1. WP Admin → **Páginas → Adicionar nova** → título "Método Bellus".
2. Em **Configurações da página**, escolha um modelo **"Página em branco / sem
   cabeçalho"** (se o tema tiver) pra não brigar com o menu do tema.
3. Adicione um bloco **"HTML personalizado"** e cole o conteúdo de `index.html`
   **de dentro do `<body>`** (sem as tags `<html>`/`<head>`).
4. O CSS está todo no `<style>` no topo — cole ele junto, dentro do bloco HTML.
5. Suba a foto em **Mídia** e troque `assets/cindy.png` pela URL que o WP gerar.
6. Crie 2 páginas iguais para `Política de Privacidade` e `Termos`, e ajuste os
   links no rodapé.

> Se o tema for Elementor/Divi, o caminho B1 (HTML puro numa subpasta) costuma
> dar menos dor de cabeça e preserva o layout exato.

---

## 🟩 OPÇÃO C — GoHighLevel (GHL) — ⚠️ não recomendada p/ a página inteira

> Testamos: colar a página HTML inteira no Custom Code do funil do GHL dá muita
> briga (o builder limita largura/altura e pode remover `<script>`). **Prefira a
> OPÇÃO A** (hospedar) e deixe o GHL só como CRM + formulário. Use o GHL pra
> página inteira apenas se você realmente precisar dela dentro de um funil GHL.

Use o arquivo **`index-ghl.html`** (a foto já vem embutida — não precisa subir imagem).

1. No builder do funil/site, crie uma **página em branco** e apague as seções padrão.
2. Adicione **1 Row → elemento "Custom Code" (Custom JS/HTML)**.
3. Cole **todo o conteúdo de dentro do `<body>`** do `index-ghl.html`, junto com o
   bloco `<style>` que está no topo. (O Custom Code do GHL renderiza direto na
   página, não em iframe — então funciona.)
4. As fontes do Google (`<link>`): cole em **Settings → Head Tracking Code** da
   página, ou deixe dentro do bloco mesmo.
5. Ajuste o padding da seção pra **0** pra não criar margem branca em volta.
6. **Política e Termos:** crie 2 páginas/steps no GHL com o conteúdo de
   `politica-de-privacidade.html` e `termos-de-uso.html`, e troque os 2 links do
   rodapé pelas URLs do GHL.

### 🖼️ A foto da Dra. Cindy
A foto agora está **embutida (base64) nos DOIS arquivos** (`index.html` e
`index-ghl.html`) — cada um tem ~141 KB e **não depende da pasta `assets/`**.
Ou seja: a foto aparece em qualquer preview e em qualquer hospedagem, sem precisar
subir imagem separada. Cole e funciona.

> **Se (e só se) a foto quebrar dentro do GHL:** alguns temas do GHL removem
> imagens base64 no bloco de Custom Code. Nesse caso, suba `assets/cindy.jpg` na
> **Media Library do GHL**, copie a URL pública e, no HTML, troque as fotos por
> essa URL (procure por `data:image/jpeg;base64` — são 2 blocos, um por foto).
> Isso ainda deixa a página mais leve.

---

## ✅ Por que essa página passa na política do Google

Facial harmonization normalmente esbarra em **Saúde e medicamentos** e em
**deturpação/promessas**. Esta LP foi construída pra evitar as reprovações mais
comuns:

- **Enquadrada como CURSO/educação para PROFISSIONAIS habilitados**, não como
  venda de procedimento estético ao consumidor final. Isso muda a categoria de
  risco. (Aviso explícito no topo da seção "Para quem é", no FAQ e no rodapé.)
- **Sem antes/depois de paciente** — Google e Meta restringem transformação
  corporal / imagem pessoal. Só foto profissional da Dra. Cindy.
- **Zero promessa de renda** ("ganhe R$ X", "fique rico") — Google barra
  esquemas de enriquecimento. Falamos de técnica, segurança e carreira.
- **Sem promessa de resultado clínico garantido.**
- **Transparência exigida:** Política de Privacidade + Termos de Uso + contato
  real + Instagram + cidade. Google valoriza site completo e transparente.
- **Disclaimer LGPD** e aviso de público-alvo habilitado no rodapé.
- **Preço tratado no WhatsApp** (sua escolha) — permitido; a transparência de
  valores fica na conversa e está explicada no FAQ ("Qual é o investimento").

### ⚠️ Antes de subir a campanha, confira / ajuste você:
1. **Dados da empresa no rodapé** — se a Cindy tiver CNPJ/razão social, ideal
   adicionar (aumenta confiança na revisão do Google). Hoje está com nome +
   contato + cidade.
2. **Endereço do evento** — está "São José do Rio Preto — SP". Se quiser, ponha
   o endereço completo do local da imersão.
3. **Data da turma** — a página mostra **"13 a 18 de julho"** (peguei dos seus
   criativos). Se a próxima turma for outra, edite no `index.html` em 2 lugares:
   a `hero-note` (procure "Próxima turma") e o FAQ "Onde e quando acontece".
4. **Depoimentos** — usei 3 depoimentos de exemplo (nomes fictícios) com
   ressalva de "resultados variam". **Troque por depoimentos reais** de alunas
   assim que possível (screenshots reais convertem mais e são mais honestos).
   Evite depoimento que prometa resultado financeiro.
5. **Google Ads:** rode como **"Não segmentar por características sensíveis"**,
   evite palavras como "botox" no título do anúncio (use "harmonização
   orofacial" / "toxina botulínica" no corpo), e aponte pra esta URL com as
   páginas de privacidade/termos acessíveis.

---

## ✏️ Trocar a foto ou textos

- **Foto:** substitua `assets/cindy.png` por outra com o mesmo nome (ou edite o
  `src` no HTML). Ideal vertical, fundo neutro/marrom pra casar com o layout.
- **Cores da marca (já aplicadas):** marrom `#352A22`, dourado `#E0BC8C` /
  `#C79A63`, creme `#FAF4EC`. Ficam no `:root` do `<style>`, muda tudo de uma vez.
- **Fontes:** Playfair Display (títulos) + Montserrat (texto) — as mesmas dos
  seus criativos.
