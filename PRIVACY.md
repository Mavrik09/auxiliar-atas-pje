# Política de Privacidade — Auxiliar de Atas PJe

Esta política descreve quais dados a extensão pode processar, por que são processados, com quem são compartilhados e como o usuário pode controlar esses dados.

## Resumo

- A extensão processa informações exibidas nas páginas do PJe para gerar documentos (ex.: número do processo, partes, advogados, juízo, data/hora de audiência, sala/links de audiência e texto selecionado).
- Parte do processamento ocorre localmente no navegador; quando o recurso de geração/preview remoto é usado, os dados são enviados ao backend `https://api-cabe-alho.vercel.app`.
- Os dados são enviados somente com a ação explícita do usuário (por exemplo, ao solicitar geração/preview de documento).

## Que dados podem ser processados

- Número do processo
- Nomes das partes
- Nomes e registros dos advogados (OAB quando disponível)
- Juízo/unidade
- Data e hora de audiência
- Sala ou link de sala virtual (quando presente)
- Trechos de texto selecionados pelo usuário (opcional)
- Metadados técnicos (versão da extensão, versão do Chrome, timestamps) para fins de diagnóstico quando permitido

## Finalidade do processamento

- Gerar documentos (atas, termos de acordo, cláusulas) conforme solicitado pelo usuário
- Fornecer previews de modelos e permitir download de documentos
- Diagnosticar problemas quando o usuário enviar relatórios de erro

## Retenção e exclusão

- A extensão armazena preferências e modelos localmente no armazenamento do Chrome (`storage.local`). Esses dados permanecem no dispositivo do usuário até que ele os remova.
- Dados enviados ao backend para geração/preview são retidos no servidor apenas pelo tempo necessário para processar a solicitação. Caso deseje confirmação ou exclusão, contate o suporte em vendasbasar@gmail.com.

## Compartilhamento e terceiros

- O backend `api-cabe-alho.vercel.app` é um serviço usado para gerar documentos. Informações enviadas ao backend são usadas apenas para esse fim.
- Não vendemos, trocamos ou transferimos dados pessoais a terceiros para fins comerciais.

## Segurança

- Todas as comunicações com o backend ocorrem via HTTPS.
- Recomendamos que o usuário não envie informações sensíveis desnecessárias através da função de geração remota.

## Consentimento e controle do usuário

- O envio de dados ao backend ocorre apenas quando o usuário aciona uma operação que exige processamento remoto (por exemplo, clicar em "Gerar" ou "Preview").
- Para remover dados locais: remova modelos/configurações nas opções da extensão ou desinstale a extensão.
- Para solicitar exclusão de dados do backend ou mais informações, envie e-mail para vendasbasar@gmail.com com o assunto "Exclusão de Dados - Auxiliar de Atas PJe".

## Contato

**E-mail:** vendasbasar@gmail.com

Última atualização: 17 de maio de 2026
