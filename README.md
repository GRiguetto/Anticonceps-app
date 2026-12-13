# 💊 Anticonceps

App de celular (PWA) para acompanhar a cartela de anticoncepcional: calendário, painel com estatísticas, ciclo e pausa editáveis, lembrete diário discreto e 3 temas (Hello Kitty, Kuromi e Keroppi).

Feito em **HTML + CSS + JavaScript puro**: sem framework, sem build, sem dependências, sem backend. Todos os dados ficam **somente no celular** de quem usa (`localStorage`).

> ⚠️ O app é apenas um lembrete/organizador. Não substitui orientação médica.

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Estrutura do repositório](#2-estrutura-do-repositório)
3. [Como rodar localmente](#3-como-rodar-localmente)
4. [Deploy (GitHub Pages) e instalação no celular](#4-deploy-github-pages-e-instalação-no-celular)
5. [Arquitetura do `index.html`](#5-arquitetura-do-indexhtml)
6. [Modelo de dados](#6-modelo-de-dados)
7. [Lógica do ciclo (o coração do app)](#7-lógica-do-ciclo-o-coração-do-app)
8. [Telas e funções](#8-telas-e-funções)
9. [Temas](#9-temas)
10. [Notificações](#10-notificações)
11. [PWA: manifest, service worker e ícones](#11-pwa-manifest-service-worker-e-ícones)
12. [Datas e fuso horário](#12-datas-e-fuso-horário)
13. [Receitas de manutenção ("como eu faço X?")](#13-receitas-de-manutenção-como-eu-faço-x)
14. [Checklist de testes manuais](#14-checklist-de-testes-manuais)
15. [Problemas conhecidos e limitações](#15-problemas-conhecidos-e-limitações)
16. [Troubleshooting](#16-troubleshooting)
17. [Roadmap / ideias futuras](#17-roadmap--ideias-futuras)

---

## 1. Visão geral

| Item | Valor |
|---|---|
| Nome do app | Anticonceps |
| Tipo | PWA (Progressive Web App), instalável na tela inicial |
| Linguagens | HTML, CSS, JavaScript (ES2017+) |
| Idioma / locale | pt-BR (`lang="pt-BR"`, datas via `toLocaleDateString('pt-BR')`) |
| Persistência | `localStorage`, chave `anticonceps_v1` |
| Backend | Nenhum |
| Build | Nenhum (basta servir os arquivos estáticos) |
| Funciona offline | Sim (service worker com cache) |
| Hospedagem sugerida | GitHub Pages |

### Funcionalidades

- **Hoje**: anel de progresso do dia do ciclo, botão "Tomei 💊", sequência de dias e contagem regressiva para a pausa/nova cartela.
- **Calendário**: visão mensal com dias tomados, pausa, esquecidos e hoje. Toque num dia de pílula para marcar/desmarcar (inclusive retroativo).
- **Painel**: adesão (%), sequência, progresso da cartela atual, próximas datas de pausa e nova cartela, barras dos últimos 14 dias e dicas.
- **Ajustes**: tema, duração do ciclo e da pausa (com atalhos 21+7, 24+4, 28+0), primeiro dia da cartela, horário e texto da notificação, nome, apagar dados.
- **Notificação discreta** com texto personalizável (padrão: "Hora do seu lembrete 💗") e **lembrete de reforço** se ainda não tomou.
- **Horário real** da tomada + card de **regularidade** no Painel.
- **Humor e observação do dia** (card em Hoje; emoji aparece no calendário).
- **Aviso de fim de cartela** (últimos 5 dias), **confete** temático ao marcar "Tomei" e **backup** em JSON (exportar/importar).

---

## 2. Estrutura do repositório

```
anticonceps/
├── index.html            # App inteiro: HTML + CSS + JS (arquivo único)
├── manifest.webmanifest  # Metadados do PWA (nome, ícones, cores, modo standalone)
├── sw.js                 # Service worker (cache offline + clique na notificação)
├── icon-192.png          # Ícone 192x192 (Android, apple-touch-icon, notificações)
├── icon-512.png          # Ícone 512x512 (splash / instalação)
├── icon-maskable-512.png # Ícone maskable com margem de segurança (Android adaptativo)
└── README.md             # Este arquivo
```

**Regra importante:** todos os arquivos ficam **na mesma pasta (raiz do site)**. Os caminhos no `index.html`, no `manifest` e no `sw.js` são relativos (`./`, `sw.js`, `icon-192.png`). Se mover para uma subpasta, mova tudo junto.

---

## 3. Como rodar localmente

Service worker e notificações exigem **HTTPS ou `localhost`**. Abrir o `index.html` com duplo clique (`file://`) **não** registra o service worker.

### Opção A: VS Code + Live Server
1. Instale a extensão **Live Server**.
2. Clique direito no `index.html` → **Open with Live Server**.
3. Abre em `http://127.0.0.1:5500`.

### Opção B: Python
```bash
cd anticonceps
python3 -m http.server 8080
# abrir http://localhost:8080
```

### Testar no celular durante o desenvolvimento
- Celular e PC na mesma rede Wi-Fi, acessar `http://IP-DO-PC:8080`.
- Atenção: fora de `localhost`, **sem HTTPS** o navegador bloqueia service worker/notificações. Para testar essas partes no celular, use o deploy no GitHub Pages (HTTPS) ou um túnel (ex.: `ngrok`, `cloudflared`).
- Chrome do PC: `chrome://inspect/#devices` permite depurar o Chrome do Android via USB.

### Dica de depuração
Chrome DevTools → aba **Application**:
- **Manifest**: valida ícones e instalabilidade.
- **Service Workers**: "Update on reload", "Unregister".
- **Storage → Local Storage**: ver/editar o objeto `anticonceps_v1`.
- **Storage → Clear site data**: reseta tudo.

---

## 4. Deploy (GitHub Pages) e instalação no celular

### Deploy
1. Suba os arquivos na **raiz** do repositório (branch `main`).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch** → branch `main`, pasta `/ (root)` → Save.
3. Aguarde ~1 min. O link fica `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.
4. A cada `git push`, o site atualiza sozinho (veja [seção 11](#11-pwa-manifest-service-worker-e-ícones) sobre cache).

### Instalar no celular

| Sistema | Como instalar |
|---|---|
| **Android (Chrome)** | Abrir o link → menu ⋮ → **Instalar app** (ou "Adicionar à tela inicial") |
| **iPhone (Safari)** | Abrir o link **no Safari** → botão Compartilhar → **Adicionar à Tela de Início** |

Depois de instalar, abrir pelo ícone (modo standalone, sem barra do navegador) e ativar as notificações em **Ajustes**.

> No iPhone, notificações web só funcionam com o app **instalado na Tela de Início** e iOS 16.4 ou superior.

---

## 5. Arquitetura do `index.html`

O arquivo tem 3 blocos:

```
<head>   → meta tags PWA (viewport, theme-color, manifest, apple-touch-icon)
<style>  → CSS (variáveis de tema + componentes)
<body>   → <header id="ttl|dec">, <main id="app">, <nav id="nav">
<script> → estado, lógica do ciclo, páginas, notificações, render()
```

### Fluxo de renderização

```mermaid
flowchart TD
    A[Usuário interage] --> B[Handler inline onclick / onchange]
    B --> C[Altera S e chama save]
    C --> D[render]
    D --> E[Aplica data-theme no body e theme-color]
    D --> F[Escreve título e decoração do header]
    D --> G{tab atual}
    G -->|h| H[pgHoje]
    G -->|c| I[pgCal]
    G -->|p| J[pgPainel]
    G -->|a| K[pgAjustes]
    H & I & J & K --> L[innerHTML de #app]
    D --> M[Reconstrói a nav #nav]
```

Padrão do projeto: **estado global `S` → função `pgXxx()` devolve string HTML → `render()` injeta em `#app`**. Não há virtual DOM nem frameworks: toda mudança re-renderiza a tela inteira (barato nesse tamanho).

### Variáveis globais principais

| Variável | Para que serve |
|---|---|
| `K` | Chave do `localStorage` (`'anticonceps_v1'`) |
| `S` | Estado do app (ver [seção 6](#6-modelo-de-dados)) |
| `T` | Config dos temas (emoji, nome, cor de fundo, decoração do header) |
| `tab` | Aba atual: `'h'` Hoje, `'c'` Calendário, `'p'` Painel, `'a'` Ajustes |
| `cm` | `Date` do mês exibido no calendário (sempre no dia 1) |
| `reg` | `ServiceWorkerRegistration` (usado para exibir notificações) |

### Helpers utilitários

| Função | O que faz |
|---|---|
| `$(sel)` | `document.querySelector` |
| `iso(date)` | `Date` → `'YYYY-MM-DD'` **no fuso local** |
| `parse('YYYY-MM-DD')` | String → `Date` à meia-noite local |
| `diff(a, b)` | Diferença em **dias** entre duas datas ISO (`a - b`) |
| `addDays(iso, n)` | Soma `n` dias (negativo subtrai) e devolve ISO |
| `fmt(iso)` | `'dd/mm'` em pt-BR |
| `save()` | Grava `S` no `localStorage` |

---

## 6. Modelo de dados

Tudo vive em **um único objeto** salvo como JSON em `localStorage['anticonceps_v1']`:

```jsonc
{
  "name": "Nicole",                    // nome exibido no header ("Oi, Nicole!")
  "theme": "kitty",                    // "kitty" | "kuromi" | "keroppi"
  "cyc": 21,                           // dias de pílula por cartela
  "pause": 7,                          // dias de pausa (0 = uso contínuo)
  "start": "2026-12-01",               // 1º dia de pílula do ciclo (âncora de todo o cálculo)
  "time": "21:00",                     // horário do lembrete (HH:MM, 24h)
  "notif": false,                      // lembrete ligado?
  "msg": "Hora do seu lembrete 💗",    // texto da notificação
  "taken": { "2026-12-01": "21:08", "2026-11-30": 1 }, // chave = data ISO; valor = "HH:MM" (marcado no próprio dia) ou 1 (retroativo)
  "rem": true,                         // lembrete de reforço ligado?
  "rtime": "22:00",                    // horário do reforço
  "notes": { "2026-12-01": { "m": "🙂", "t": "texto" } }, // humor (m) e observação (t) por dia
  "last": "2026-12-01",                // (runtime) último dia em que a notificação principal disparou
  "lt": 1765580000000,                 // (runtime) timestamp desse disparo (reforço só após 30 min)
  "rlast": "2026-12-01"                // (runtime) último dia em que o reforço disparou
}
```

Notas:
- `taken` é um **mapa** `{ 'YYYY-MM-DD': 1 }`. Desmarcar = `delete S.taken[d]`.
- `last` só aparece depois do primeiro disparo; evita notificar mais de 1x por dia.
- Os valores padrão (primeiro uso) estão na linha `let S = JSON.parse(...) || {...}`. `start` padrão é **hoje**.
- **Não há versionamento/migração.** Se mudar o formato de `S`, crie uma nova chave (`anticonceps_v2`) e escreva uma migração, ou garanta valores padrão para campos novos (ver [seção 13](#13-receitas-de-manutenção-como-eu-faço-x)).

---

## 7. Lógica do ciclo (o coração do app)

Tudo parte de **uma data âncora (`S.start`)** e de **duas durações** (`S.cyc` e `S.pause`). O ciclo completo tem `t = cyc + pause` dias e se repete infinitamente, para frente e para trás.

```js
function info(ds){
  const t = S.cyc + S.pause;
  const i = ((diff(ds, S.start) % t) + t) % t;   // posição 0..t-1 dentro do ciclo (módulo positivo)
  return i < S.cyc
    ? { pill: true,  n: i + 1,        i }        // dia de pílula nº n
    : { pill: false, n: i - S.cyc + 1, i };      // dia de pausa nº n
}
```

- `pill` → `true` se é dia de tomar; `false` se é pausa.
- `n` → número do dia **dentro da fase** (1..cyc ou 1..pause).
- `i` → posição bruta no ciclo (0..t-1). É usada para achar o início da cartela (`hoje - i`).
- O `((x % t) + t) % t` garante módulo positivo mesmo para datas **antes** de `start`.

### Exemplo (21 + 7, início em 01/12)

| Data | `i` | Resultado |
|---|---|---|
| 01/12 | 0 | pílula, dia 1 |
| 21/12 | 20 | pílula, dia 21 |
| 22/12 | 21 | **pausa**, dia 1 |
| 28/12 | 27 | pausa, dia 7 |
| 29/12 | 0 | pílula, dia 1 (nova cartela) |

### Uso contínuo (28 + 0)
Com `pause = 0`, `t = cyc` e `i < cyc` é sempre verdadeiro: nunca há pausa. Os textos mudam para "nova cartela" (ver `pgHoje` e `pgPainel`).

### Cálculos derivados

**Dias até a próxima mudança de fase** (em `pgHoje` e `pgPainel`):
```js
left = f.pill ? S.cyc - f.i : S.pause - f.n + 1;
// pílula: dias até começar a pausa; pausa: dias até começar nova cartela
```

**Datas da próxima pausa / próxima cartela** (`pgPainel`):
```js
pStart = f.pill ? addDays(hoje, left) : addDays(hoje, left + S.cyc);
nStart = f.pill ? addDays(hoje, left + S.pause) : addDays(hoje, left);
```

**Sequência (`streak()`)**: parte de hoje (ou de ontem, se hoje é dia de pílula ainda não tomado) e anda para trás. Dias de pausa são **ignorados** (não quebram nem somam). Para no primeiro dia de pílula não tomado ou ao passar de `S.start`.

**Adesão (`adher()`)**: de `S.start` até hoje, conta dias de pílula tomados e dias de pílula **passados** não tomados. O dia de hoje só entra se já foi tomado (não penaliza antes do fim do dia). Se não há dias contáveis, devolve 100.

**Progresso da cartela (Painel)**: `got/tot` conta dias tomados entre o início da cartela atual (`hoje - i`) e hoje. Em pausa, mostra 🌙.

**Anel de progresso (Hoje)**: `<circle r=52>` com `stroke-dasharray = "${pct * 326.7} 326.7"` (326.7 ≈ 2π·52). `pct = n / total da fase`. Girado −90° para começar no topo.

---

## 8. Telas e funções

### 🏠 Hoje: `pgHoje()`
- Calcula `f = info(hoje)` e mostra o anel, "Dia N de X" e a mensagem de estado.
- Se é dia de pílula, mostra o botão que chama `toggle('YYYY-MM-DD')`.
- Chips: sequência e contagem para pausa/nova cartela (com data); nos **últimos 5 dias da cartela** aparece o chip 🛒.
- Ao marcar "Tomei" no próprio dia, grava o horário (`"HH:MM"`) e mostra "Marcado às ...". Marcações retroativas gravam `1`.
- `toggle()` chama `boom()` (confete com os emojis do tema, animação CSS `.fx`).
- `noteCard(d)` + `setNote(d,k,v)`: humor (toque de novo no mesmo emoji remove) e observação do dia.

### 📅 Calendário: `pgCal()`
- Mês definido por `cm`; navegação por `mv(±1)`.
- Grid de 7 colunas. `first = getDay()` do dia 1 gera células vazias (`.d.out`) antes do dia 1.
- Classes de cada célula:

| Classe | Significado |
|---|---|
| `.pz` | Dia de pausa (🌙) |
| `.tk` | Pílula tomada (✓) |
| `.ms` | Pílula **esquecida** (passado, ≥ `start`, não tomada): contorno tracejado |
| `.td` | Hoje (anel externo) |
| (nenhuma) | Dia de pílula futuro/sem marcação |

- Clicável somente se `pill && d <= hoje && d >= S.start` (não dá pra marcar o futuro nem antes do início).

### 📊 Painel: `pgPainel()`
- 4 cards: adesão, sequência, progresso da cartela, dias para pausa/nova cartela.
- Card "Próximas datas".
- Barras dos últimos 14 dias: classe `y` = tomado, `p` = pausa, vazio = não marcado.
- Card de dicas (texto fixo, editável direto no HTML da função) + aviso médico.

### ⚙️ Ajustes: `pgAjustes()`
- **Tema**: cards clicáveis; ao clicar muda `S.theme`, salva e re-renderiza.
- **Ciclo**: atalhos `21+7`, `24+4`, `28+0` e inputs numéricos (`cyc` mín. 1; `pause` mín. 0).
- **Primeiro dia da cartela atual** (`S.start`): âncora do cálculo. **Mudar isso reescreve o passado** (o calendário é recalculado; `taken` não muda).
- **Lembrete**: horário, texto, botão ligar/desligar (`setNotif()`), botão de teste.
- **Reforço**: botão liga/desliga (`S.rem`) e horário (`S.rtime`).
- **Backup**: `expBackup()` baixa um `.json`; `impBackup(file)` valida (`cyc` numérico e `taken` objeto), pede confirmação e substitui o estado.
- **Nome** e **Apagar meus dados** (`localStorage.removeItem(K)` + reload).
- Os inputs usam `onchange` (dispara ao sair do campo), não `oninput`, para não perder o foco a cada tecla já que a tela re-renderiza.

### Navegação
`#nav` é reconstruída em `render()` com 4 botões. Trocar de aba: `tab='x'; render(); scrollTo(0,0)`.

### Referência rápida de funções

| Função | Responsabilidade |
|---|---|
| `info(ds)` | Fase e número do dia para qualquer data |
| `streak()` | Sequência atual de dias tomados |
| `adher()` | % de adesão |
| `toggle(d)` | Marca/desmarca um dia, salva, re-renderiza |
| `mv(n)` | Muda o mês do calendário |
| `pgHoje/pgCal/pgPainel/pgAjustes` | Devolvem o HTML de cada aba |
| `setNotif()` | Liga/desliga notificações (pede permissão) |
| `notify(t,b)` | Exibe uma notificação (via service worker) |
| `tick()` | Verifica se é hora de notificar |
| `render()` | Re-renderiza tudo |
| `esc(s)` | Escapa HTML (usado em nome, mensagem e observações) |
| `boom()` | Confete temático |
| `setNote(d,k,v)` / `noteCard(d)` | Humor e observação do dia |
| `regul()` | Card de regularidade do horário (Painel) |
| `expBackup()` / `impBackup(f)` | Backup JSON |

---

## 9. Temas

Cada tema é um bloco de **variáveis CSS** em `[data-theme=...]`. O `render()` coloca `data-theme` no `<body>`.

| Variável | Uso |
|---|---|
| `--bg` | Fundo da página |
| `--card` | Fundo dos cards e da nav |
| `--ac` | Cor principal (botões, "tomado", anel) |
| `--ac2` | Cor suave (dias normais, chips, bordas) |
| `--tx` | Cor do texto |
| `--pz` | Cor da pausa |

| Tema | Chave | Paleta | Emoji / decoração |
|---|---|---|---|
| Hello Kitty | `kitty` (padrão em `:root`) | rosa | 🎀 · 🎀💗🌸 |
| Kuromi | `kuromi` | preto + roxo | 🦇 · 🦇💜🖤 |
| Keroppi | `keroppi` | branco + verde | 🐸 · 🐸🍃💚 |

O objeto JS `T` complementa o CSS com: `e` (emoji do título), `n` (nome mostrado nos Ajustes), `bg` (cor aplicada em `<meta name="theme-color">`, que pinta a barra de status do celular) e `d` (decoração do header).

> Os temas usam só cores e emojis. Se for adicionar imagens/ilustrações dos personagens, lembre que são marcas registradas (Sanrio); o uso é pessoal.

---

## 10. Notificações

### Como funciona hoje

```mermaid
sequenceDiagram
    participant U as Usuária
    participant A as App (index.html)
    participant SW as Service Worker
    U->>A: Ajustes → Ligar notificações
    A->>U: Notification.requestPermission()
    U-->>A: granted
    A->>A: S.notif = true (save)
    loop a cada 30s, ao abrir o app e ao voltar o foco (visibilitychange)
        A->>A: tick(): é dia de pílula, não tomou, hora ≥ S.time e S.last ≠ hoje?
        A->>SW: registration.showNotification('Lembrete', {body: S.msg})
        A->>A: S.last = hoje (save)
    end
    U->>SW: Toca na notificação
    SW->>A: foca a janela aberta (ou abre './')
```

Pontos-chave:
- `tick()` roda em `setInterval(tick, 30000)`, em `visibilitychange` e uma vez no carregamento.
- Condições para disparar: `S.notif` ligado, permissão `granted`, hoje é **dia de pílula**, **ainda não tomou**, hora atual `>= S.time` (comparação de string `HH:MM`) e `S.last !== hoje`.
- Dispara **no máximo 1 vez por dia**.
- Usa `registration.showNotification` (funciona em Android/iOS PWA); se falhar, cai em `new Notification(...)`.
- Texto discreto e configurável (`S.msg`); título fixo "Lembrete".
- Ao tocar na notificação, `sw.js` (`notificationclick`) foca o app ou o abre.
- **Reforço**: se `S.rem`, ainda não tomou, a 1ª notificação já disparou há mais de 30 min (`S.lt`) e `hora >= S.rtime`, dispara uma 2ª vez no dia (`S.rlast` evita repetir).

### ⚠️ Limitação importante
Um PWA **não consegue agendar** notificação para um horário futuro com o app totalmente fechado sem um **servidor de push**. O padrão `Notification Triggers` (agendamento local) foi descontinuado. Na prática:
- O lembrete dispara enquanto o app/aba está aberto ou em segundo plano (e o navegador não o suspendeu).
- Se o app estava fechado, o lembrete dispara **quando ela abrir o app depois do horário**.

### Como tornar 100% confiável (opções futuras)

| Opção | Resumo | Prós | Contras |
|---|---|---|---|
| **Capacitor + Local Notifications** | Empacota esse mesmo código como app nativo e agenda notificações locais no sistema | Não precisa de servidor; confiável | Android: gera APK. iPhone: exige conta Apple Developer (paga) |
| **Web Push (VAPID) + servidor** | Servidor mínimo envia push no horário escolhido | Continua PWA | Precisa de backend, armazenar subscription, cron; mais complexidade e privacidade |
| **Lembrete via calendário** | Exportar evento `.ics` recorrente | Simples | Menos integrado ao app |

Se migrar para **Capacitor**: instalar `@capacitor/local-notifications`, agendar uma notificação diária repetida no horário `S.time` (e cancelar/reagendar quando o ciclo, a pausa ou o horário mudarem). A lógica de ciclo (`info`) pode ser reaproveitada para saber em quais dias agendar.

---

## 11. PWA: manifest, service worker e ícones

### `manifest.webmanifest`
Define nome (`Anticonceps`), `short_name`, `start_url: "./"`, `scope: "./"`, `display: "standalone"` (sem barra do navegador), `background_color`/`theme_color`, `lang: "pt-BR"` e os ícones 192/512 com `purpose: "any maskable"`.

> O ícone atual **não tem área de segurança** própria para `maskable`. Se o Android cortar o ícone de forma estranha, gere uma versão com mais margem (conteúdo dentro de ~60% central).

### `sw.js`: service worker
- `const C = 'anticonceps-v2'`: **nome/versão do cache**.
- **install**: pré-carrega `['./','index.html','manifest.webmanifest','icon-192.png','icon-512.png','icon-maskable-512.png']` e chama `skipWaiting()`.
- **activate**: apaga caches com nome diferente de `C` e chama `clients.claim()`.
- **fetch**: estratégia **network-first com fallback para cache**: tenta a rede, guarda uma cópia no cache e, se estiver offline, responde com o cache. Ou seja, **updates chegam sozinhos** quando há internet.
- **notificationclick**: fecha a notificação e foca a janela existente (ou abre `./`).

**Ao adicionar um arquivo novo** (ex.: nova imagem/CSS externo), inclua o nome na lista `F` do `sw.js` para ele funcionar offline.
**Para forçar limpeza do cache antigo**, incremente `C` (ex.: `'anticonceps-v3'`).

### Ícones
Gerados com Python/Pillow (cápsula branca/rosa sobre fundo rosa). Para regenerar:

```python
from PIL import Image, ImageDraw
S = 512
im = Image.new('RGB', (S, S), '#ff5fa2')
cap = Image.new('RGBA', (S, S), (0, 0, 0, 0)); d = ImageDraw.Draw(cap)
d.rounded_rectangle((96, 176, 416, 336), radius=80, fill='#ffffff')
d.rounded_rectangle((256, 176, 416, 336), radius=80, fill='#ffd1e5')
d.rectangle((256, 176, 336, 336), fill='#ffd1e5')
cap = cap.rotate(45, resample=Image.BICUBIC)
im.paste(cap, (0, 0), cap)
im.save('icon-512.png'); im.resize((192, 192), Image.LANCZOS).save('icon-192.png')
```
(`pip install pillow`). Pode também trocar pelos PNGs feitos à mão, mantendo os mesmos nomes e tamanhos.

---

## 12. Datas e fuso horário

Armadilha clássica de JS: `new Date().toISOString()` devolve **UTC**, o que no Brasil (UTC−3) faz o "dia" virar às 21h. Por isso:

- `iso(d)` corrige o offset (`getTimezoneOffset()`) antes de `toISOString()` → sempre o **dia local**.
- `parse('YYYY-MM-DD')` usa `new Date(y, m-1, d)` (meia-noite **local**), nunca `new Date('YYYY-MM-DD')` (que seria UTC).
- `addDays` usa `new Date(y, m, d + n)`, que lida com virada de mês/ano e horário de verão.
- `diff` usa `Math.round(ms / 864e5)` para absorver diferenças de 1h do horário de verão.

**Regra:** nunca compare/some datas como milissegundos soltos; sempre passe por `iso/parse/addDays/diff`.

---

## 13. Receitas de manutenção ("como eu faço X?")

### Adicionar um novo tema
1. **CSS**: criar o bloco com as 6 variáveis.
   ```css
   [data-theme=meutema]{--bg:#...;--card:#...;--ac:#...;--ac2:#...;--tx:#...;--pz:#...}
   ```
2. **JS**: adicionar em `T`:
   ```js
   meutema:{e:'🌙',n:'Meu Tema',bg:'#......',d:'🌙✨⭐'}
   ```
3. Pronto: o card aparece sozinho em Ajustes (`Object.entries(T)`).

### Mudar os padrões de primeiro uso
Editar o objeto em `let S = JSON.parse(...) || {...}`.

### Adicionar um campo novo ao estado (sem quebrar quem já usa)
Como já existem dados salvos, **defina um valor padrão após carregar**:
```js
let S = JSON.parse(localStorage.getItem(K) || 'null') || { /* padrões */ };
S = { novoCampo: 'padrao', ...S };   // campos antigos prevalecem; novos recebem padrão
```
Depois crie o input em `pgAjustes()` com `onchange="S.novoCampo=this.value;save()"`.

### Mudar o texto das dicas
Editar a `<ul>` do card "Dicas rápidas" em `pgPainel()`.

### Mudar os atalhos de ciclo (21+7, 24+4, 28+0)
Array `[[21,7],[24,4],[28,0]]` em `pgAjustes()`.

### Mudar o intervalo de checagem da notificação
`setInterval(tick, 30000)` (milissegundos).

### Notificar mais de uma vez (ex.: reforço se ainda não tomou)
Trocar `S.last` (string do dia) por um contador/array de horários disparados no dia e ajustar a condição em `tick()`.

### Adicionar uma nova aba
1. Criar `pgNova()` que devolve HTML.
2. Registrar no mapa dentro de `render()`: `{h:pgHoje,c:pgCal,p:pgPainel,a:pgAjustes,n:pgNova}`.
3. Adicionar `['n','🔖','Nome']` no array de botões da `nav`.

### Backup (já implementado: `expBackup()` / `impBackup()`)
Exportar: `JSON.stringify(S)` num download (`Blob` + `<a download>`). Importar: `JSON.parse` de um arquivo e `S = {...padrões, ...importado}; save(); render()`.

### Publicar uma nova versão
`git add . && git commit -m "..." && git push`. Como o SW é network-first, o celular pega a versão nova ao abrir com internet (às vezes só na **2ª abertura**). Se mudou o `sw.js` de forma estrutural, incremente `C`.

---

## 14. Checklist de testes manuais

**Ciclo**
- [ ] Com início hoje, 21+7: hoje é "Dia 1 de 21".
- [ ] Trocar início para 22 dias atrás: hoje cai em pausa, dia 1 de 7.
- [ ] 28+0: nunca aparece pausa; texto diz "nova cartela".
- [ ] Mudar `cyc`/`pause` atualiza Hoje, Calendário e Painel.

**Marcações**
- [ ] "Tomei" marca; tocar de novo desfaz.
- [ ] Calendário: não deixa marcar dia futuro nem anterior ao início.
- [ ] Dia de pílula passado sem marca aparece tracejado.
- [ ] Sequência ignora dias de pausa.

**Temas**
- [ ] Os 3 temas trocam cores, emoji e decoração; persiste após recarregar.
- [ ] A barra de status do celular acompanha a cor do tema.

**Persistência**
- [ ] Fechar/reabrir mantém tudo.
- [ ] "Apagar meus dados" volta ao padrão.

**PWA/offline**
- [ ] DevTools → Application → Manifest sem erros.
- [ ] Modo avião: app abre normalmente.
- [ ] App instalável (Android) / adicionável (iPhone).

**Notificações**
- [ ] "Testar notificação" exibe a notificação.
- [ ] Com horário = daqui a 1 min e app aberto, dispara 1 vez.
- [ ] Não dispara se já marcou "Tomei" ou se é dia de pausa.
- [ ] Tocar na notificação abre/foca o app.

**Datas**
- [ ] Testar depois das 21h (UTC−3): o "hoje" continua o dia local.

---

## 15. Problemas conhecidos e limitações

1. **Notificação com app fechado não é garantida** (ver [seção 10](#10-notificações)).
2. **Sem sincronização automática**: dados só no aparelho. Existe **backup manual** (Ajustes → Backup), mas trocar de celular sem exportar antes perde tudo.
3. **iOS**: `localStorage` de sites abertos no Safari (não instalados) pode ser limpo após ~7 dias sem uso. Instalado na Tela de Início, é mais estável.
4. **Mudar `S.start` reescreve o passado**: dias antes do novo início deixam de contar como "esquecidos", e a fase dos dias antigos é recalculada. `taken` permanece intacto.
5. ~~Nome sem escape em `innerHTML`~~: resolvido, `esc()` é aplicado em nome, mensagem e observações. Ao criar novos campos de texto, **sempre use `esc()`**.
6. **Atualização do app**: network-first atualiza sozinho; ainda assim, instalações antigas podem exigir 2 aberturas para ver mudanças.
7. ~~Ícone `maskable` sem margem~~: resolvido com `icon-maskable-512.png` (conteúdo dentro da área segura).
8. **Sem acessibilidade avançada** (sem `aria-*`, navegação por teclado limitada nos cards clicáveis feitos com `div`).
9. Sem testes automatizados; a conferência é pelo checklist acima.

---

## 16. Troubleshooting

| Sintoma | Causa provável / solução |
|---|---|
| Opção "Instalar app" não aparece (Android) | Precisa de HTTPS, manifest válido e service worker registrado. Veja DevTools → Application. |
| No iPhone não aparece pedido de notificação | Instalar na Tela de Início primeiro (Safari → Compartilhar). Exige iOS 16.4+. |
| Notificação não chega | Verificar permissão do site/app nas configurações do celular; ligar em Ajustes; lembrar que o app precisa estar aberto/em segundo plano ([seção 10](#10-notificações)). |
| Mudei o código e o celular mostra a versão antiga | Abrir o app com internet 2x; ou incrementar `C` no `sw.js`; ou limpar dados do site. |
| Dia "vira" às 21h | Algum trecho usando `toISOString()` direto; usar sempre `iso()`. |
| Calendário mostra fase errada | Conferir `S.start`, `cyc` e `pause` em Ajustes (ou no `localStorage`). |
| Campo de texto perde o foco | Usar `onchange` (não `oninput`) nos inputs, pois a tela re-renderiza. |
| Service worker não registra | Abrindo via `file://`; use `localhost` ou HTTPS. |
| Resetar tudo | Ajustes → "Apagar meus dados" ou DevTools → Clear site data. |

---

## 17. Roadmap / ideias futuras

- [ ] Empacotar com **Capacitor** para notificações locais confiáveis (Android APK).
- [x] Exportar/importar backup em JSON.
- [x] Segundo lembrete de reforço se ainda não tomou.
- [x] Marcar horário real em que tomou e mostrar regularidade do horário.
- [x] Registrar observações do dia (sintomas, humor) com filtro no calendário.
- [x] Aviso de "faltam X dias para a cartela acabar / comprar nova".
- [ ] Marcação de atraso (tomou fora do horário) separada de "esquecido".
- [x] Animações/microinterações por tema (confete no "Tomei").
- [ ] Bloqueio por PIN/biometria (privacidade).
- [ ] Acessibilidade: `aria-label`, foco visível, `button` em vez de `div` clicável.
- [ ] Separar CSS/JS em arquivos (`style.css`, `app.js`) se o código crescer.

---

Feito com 💗 em HTML, CSS e JS puro.
