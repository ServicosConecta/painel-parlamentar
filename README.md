# Painel Parlamentar CBMMG — versão hospedável e instalável (PWA)

Versão preparada para hospedagem gratuita com HTTPS e uso no celular como
aplicativo instalável, a partir do arquivo
`Painel_CBMMG_MULTIDISPOSITIVOS_CORRIGIDO_2026.html` (original preservado,
sem alteração).

> **Antes de hospedar:** é material institucional. A hospedagem depende de
> aprovação de onde e com qual conta publicar. Nada foi publicado nem
> nenhuma conta foi criada nesta preparação.

## Arquivos (subir todos, mantendo a estrutura)

| Arquivo | Para que serve |
|---|---|
| `index.html` | O painel completo (dados eleitorais incorporados) |
| `manifest.webmanifest` | Identidade do aplicativo instalável |
| `pwa.js` | Convite de instalação (sem trava de acesso) e registro offline |
| `sw.js` | Service worker: abre offline depois da primeira visita |
| `favicon.ico` | Ícone da aba do navegador |
| `icons/icon-192.png` | Ícone do aplicativo |
| `icons/icon-512.png` | Ícone grande do aplicativo |
| `icons/icon-maskable-512.png` | Ícone adaptável (Android) |
| `icons/apple-touch-icon.png` | Ícone da Tela de Início (iPhone/iPad) |
| `404.html` | Redireciona endereços inexistentes para o painel |
| `README.md` | Este roteiro (não precisa ir ao ar, mas pode) |

Os ícones foram gerados do brasão que já estava embutido no próprio painel
(fundo branco e contorno vermelho, para destacar em telas claras e escuras).
Nenhum símbolo oficial novo foi criado.

Arquivo companheiro opcional: o link **Conciliador TSE sem Python**, dentro
da tela de importação, só funciona se
`Conciliador_TSE_CBMMG_SEM_PYTHON_2026.html` for hospedado na **mesma pasta**
do painel. Sem ele, o restante do painel funciona normalmente.

## Avisos que continuam valendo (não remover)

- **Votação não homologada**, sem confronto oficial independente com os
  resultados publicados pelo TSE. Não usar como fonte oficial nem em
  apresentação externa antes dessa conferência.
- **Gestão institucional salva apenas neste navegador/aparelho**
  (`localStorage`), sem login e sem banco compartilhado.
- **Não cadastrar informação sigilosa ou dado pessoal sensível** nesta
  versão sem autenticação: quem tiver o endereço/arquivo pode abrir, editar
  e exportar.
- Cada aparelho pode ficar com uma versão diferente da gestão
  (**divergência de versões**): para preservar ou compartilhar, exportar o
  **JSON** e o **HTML atualizado** e tratar um deles como cópia oficial.
  Limpar os dados do navegador apaga os registros locais não exportados.

## Hospedagem gratuita com HTTPS — opção 1: GitHub Pages

1. Entrar no GitHub com a conta aprovada para o material.
2. Criar um repositório novo (ex.: `painel-cbmmg`). **Atenção:** no plano
   gratuito, o repositório e o site do GitHub Pages são **públicos** —
   qualquer pessoa com o endereço abre o painel. Se isso não for aceitável
   para o material, usar a opção 2 com controle de acesso ou aguardar a
   decisão sobre sistema com login.
3. Enviar todos os arquivos da tabela acima para a raiz do repositório
   (botão **Add file → Upload files**, arrastando também a pasta `icons`).
4. Em **Settings → Pages**, escolher **Deploy from a branch**, branch
   `main`, pasta `/ (root)` e salvar.
5. Aguardar o endereço `https://<conta>.github.io/painel-cbmmg/` ficar no
   ar e abrir no celular para conferir.
6. Para atualizar depois: substituir os arquivos alterados e, se o
   `index.html` mudar, trocar a versão do cache em `sw.js`
   (`painel-cbmmg-v1` → `v2` …) para a novidade chegar a quem já instalou.

## Hospedagem gratuita com HTTPS — opção 2: Cloudflare Pages

1. Entrar na Cloudflare com a conta aprovada.
2. Em **Workers & Pages → Create → Pages → Upload assets**, criar o projeto
   (ex.: `painel-cbmmg`) e enviar a pasta com todos os arquivos.
3. O endereço `https://painel-cbmmg.pages.dev/` já nasce com HTTPS.
4. Para restringir o acesso, avaliar **Cloudflare Access** (login por
   e-mail) antes de divulgar o endereço — é a alternativa gratuita mais
   simples para não deixar o painel aberto a qualquer pessoa com o link.
5. Atualizações: novo upload dos arquivos e troca da versão do cache em
   `sw.js`, como acima.

Domínio próprio (ex.: subdomínio institucional) pode ser ligado depois, nas
duas opções, sem mudar os arquivos.

## Instalar no celular

**iPhone/iPad (Safari):** abrir o endereço HTTPS do painel → tocar em
**Compartilhar** → **Adicionar à Tela de Início** → **Adicionar**. O próprio
painel também mostra um convite de instalação com esse passo a passo.
Fechar o convite no × faz ele descansar por 7 dias naquele aparelho.

**Android (Chrome):** abrir o endereço → tocar em **Instalar** no convite do
painel ou no menu do navegador (**Instalar aplicativo** / **Adicionar à tela
inicial**).

Depois de instalado, o painel abre pelo ícone do brasão, em tela cheia, e
funciona **offline** para consulta (a base eleitoral vai incorporada). A
gestão continua local: instalar não sincroniza registros entre aparelhos.

## O que foi corrigido nesta versão

1. **Números da tela inicial:** os valores fixos antigos (votos, deputados,
   municípios e cartões dos COBs) viraram estado **“Carregando…”**; os
   totais são recalculados da base incorporada ao abrir. Sem JavaScript,
   nenhum número errado é exibido — aparece a orientação para abrir o
   endereço HTTPS no Chrome/Safari.
2. **Nome:** título da aba, rodapé e tela de importação de “Painel Desktop”
   para **Painel Parlamentar Multidispositivos**; arquivos exportados
   renomeados de `DESKTOP` para `MULTIDISPOSITIVOS`.
3. **PWA:** manifesto, ícones do brasão, service worker offline e convite
   de instalação sem trava de acesso (quem chega pelo endereço usa direto;
   instalar é convite, não exigência).
4. **Exportações:** o HTML atualizado exportado sai sem referências ao
   manifesto/script de instalação, para funcionar sozinho como arquivo.
5. **Segurança (auditoria rápida):** campos importados continuam escapados
   na exibição (`esc`/`h`); a exportação CSV principal ganhou a mesma
   proteção contra fórmula que a gestão já tinha (célula começando com
   `=`, `+`, `-` ou `@` é neutralizada). Não há dados institucionais
   preenchidos nesta base.

## Limites conhecidos

- Sem login nem controle de acesso no próprio painel (decisão separada:
  sistema compartilhado com autenticação).
- Gestão local por aparelho, com risco de divergência de versões e perda
  ao limpar o navegador — exportar JSON/HTML com frequência.
- Base eleitoral incorporada no `index.html` (~1,3 MB): atualizar os votos
  exige importar no painel e republicar o arquivo exportado (ou gerar nova
  versão), trocando a versão do cache em `sw.js`.
- Ícones gerados de um brasão de 256 px embutido no painel: nítidos no
  tamanho de uso; se houver o brasão oficial em alta resolução, vale
  regenerar os ícones a partir dele.
