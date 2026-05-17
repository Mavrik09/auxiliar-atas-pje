# Auxiliar de Atas PJe

Extensão Chrome de produtividade para **conciliadores e mediadores** que atuam no sistema PJe (Processo Judicial Eletrônico). Captura automaticamente os dados do processo e gera atas, termos de acordo e cláusulas a partir de modelos personalizáveis.

---

## Funcionalidades

- **Extração automática de dados**: lê número do processo, partes, advogados e informações da audiência diretamente da página do PJe.
- **Geração de documentos**: gera atas de audiência, termos de acordo e cláusulas preenchidos com os dados extraídos.
- **Painel lateral (Side Panel)**: interface integrada ao Chrome para uso sem sair da página do processo.
- **Lembretes de audiência**: configura notificações via Chrome Alarms para não perder prazos.
- **Download de modelos**: baixa templates de documentos pré-formatados.
- **Cópia para área de transferência**: copia o conteúdo gerado com um clique.

---

## Requisitos

- Google Chrome (versão 114 ou superior) com suporte a **Manifest V3**
- Acesso ao sistema PJe (domínio `*/pje/*` ou `*/processo/*`)

---

## Instalação local (modo desenvolvedor)

1. Clone ou baixe este repositório:
   ```bash
   git clone https://github.com/maysondamasceno74/auxiliar-atas-pje.git
   ```
2. Abra o Chrome e acesse `chrome://extensions/`
3. Ative o **Modo do desenvolvedor** (canto superior direito)
4. Clique em **Carregar sem compactação** (*Load unpacked*)
5. Selecione a pasta `extensao_pje_atas_v2_clean`
6. A extensão aparecerá na barra de ferramentas do Chrome

---

## Como usar

1. Acesse o PJe e abra um processo
2. Clique no ícone da extensão na barra do Chrome
3. O **painel lateral** abrirá automaticamente com os dados do processo capturados
4. Escolha o tipo de documento a gerar (ata, acordo ou cláusula)
5. Edite o conteúdo se necessário e copie ou baixe o documento final

---

## Permissões utilizadas

| Permissão | Finalidade |
|-----------|-----------|
| `storage` | Salvar modelos e configurações do usuário localmente |
| `tabs` | Identificar a aba ativa no PJe |
| `sidePanel` | Exibir o painel lateral integrado ao Chrome |
| `clipboardWrite` | Copiar documentos gerados para a área de transferência |
| `alarms` | Configurar lembretes e notificações de audiência |
| `notifications` | Exibir alertas de audiência ao usuário |
| `webNavigation` | Detectar navegação nas páginas do PJe |
| `downloads` | Baixar modelos de documentos |
| `http://*/pje/*`, `https://*/pje/*` | Acessar páginas do PJe para extração de dados |
| `http://*/processo/*`, `https://*/processo/*` | Acessar páginas de processo no PJe |
| `https://api-cabe-alho.vercel.app/*` | Comunicação com o backend para geração dos documentos |

---

## Política de privacidade

- Esta extensão **não coleta, armazena ou transmite dados pessoais** fora do seu dispositivo, exceto os dados do processo enviados ao backend (`api-cabe-alho.vercel.app`) exclusivamente para a geração dos documentos solicitados pelo usuário.
- Nenhum dado é compartilhado com terceiros ou armazenado permanentemente no servidor.
- Todas as configurações e modelos são salvos **localmente** no armazenamento do Chrome do próprio usuário.
- O uso desta extensão está condicionado às políticas de uso do sistema PJe do tribunal correspondente.

---

## Suporte

Dúvidas, sugestões ou problemas? Entre em contato:

**E-mail:** [vendasbasar@gmail.com](mailto:vendasbasar@gmail.com)

Informe no e-mail:
- Versão do Chrome utilizada
- Tribunal/sistema PJe (ex.: TJDFT, TRT, etc.)
- Descrição do problema ou sugestão

---

## Licença

Uso interno / distribuição restrita. Consulte o desenvolvedor para termos de uso.
