# Briefing de Criação de Site — Maw Tech

Formulário interativo que a Maw Tech envia para o cliente antes de começar um site. Em vez de um documento solto ou de uma call longa, o cliente responde às perguntas em **7 etapas**, vê o próprio progresso e, no fim, devolve as respostas por link, WhatsApp, Markdown ou PDF.

![Etapa de identificação e contato](docs/screenshots/1-contato.webp)

## Como funciona

1. **Responda por etapas.** São 7 passos: Identificação e Contato, Sobre a Empresa, Público e Mercado, Objetivos do Site, Design e Estilo, Recursos e Páginas, Prazos e Custos. A barra lateral mostra o passo atual e o percentual de campos preenchidos.
2. **Salvamento automático.** Cada resposta fica salva no navegador (`localStorage`). Dá para fechar a página e continuar depois de onde parou.
3. **Escolhas visuais.** Objetivos, estilo visual e recursos são cartões clicáveis, e não listas longas de texto.
4. **Envie as respostas.** Na tela final o cliente escolhe como devolver o briefing:
   - **Link único:** todas as respostas vão codificadas na própria URL (`#respostas=…`). Quem abre o link vê o briefing preenchido, sem precisar de servidor.
   - **WhatsApp:** abre uma mensagem pronta com o nome da empresa e o link único.
   - **Markdown:** copia o briefing formatado para colar no Notion ou no Slack.
   - **PDF:** abre a impressão do navegador para salvar em PDF, já com o nome da empresa no arquivo.

O botão **Preencher Exemplo** preenche tudo com dados fictícios para demonstração, e **Limpar Tudo** zera o progresso.

| Design e Estilo |
|---|
| ![Etapa de design e estilo](docs/screenshots/2-design.webp) |

## Stack

- HTML, CSS e JavaScript puros, sem dependências e sem build
- Persistência local com `localStorage`
- Compartilhamento por URL com as respostas codificadas em Base64 (seguro para acentos e emojis)

---

> 🔒 **O código-fonte deste projeto é privado.** Este repositório é uma vitrine pública com a descrição e as telas do produto.
>
> Feito por **[Mateus Westin](https://github.com/MateusWestin)** · [Maw Tech](https://www.mawtech.com.br) · [mateuswestin.com](https://mateuswestin.com/)
