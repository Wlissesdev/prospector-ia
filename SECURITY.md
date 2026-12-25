# Prospector IA — Security baseline

Consulte também docs/PRIVACY_SECURITY.md.

## Modelo de execução
O aplicativo é local (Streamlit em localhost), usa SQLite e pode armazenar evidências, arquivos CSV, notas e contatos comerciais. Proteja a conta do sistema operacional e a pasta de dados; backups também contêm dados pessoais/comerciais.

## Controles no repositório
- Senhas, cookies e tokens não são gravados no SQLite ou logs.
- LLMs/serviços externos não recebem dados por padrão.
- Visita de URL só é iniciada por ação explícita; HTTP(S), DNS/IP público, timeout, bytes e redirecionamentos são limitados.
- Upload de evidência limita extensões, tamanho, diretório e calcula hash SHA-256.
- Exportação CSV trata conteúdo que poderia virar fórmula de planilha.
- Mensagens são rascunhos; o envio externo continua manual.
- Backup SQLite usa API de backup e verificação de integridade; restauração exige confirmação e cria cópia de segurança.

## Operação recomendada
- Vincule Streamlit a 127.0.0.1; não exponha 8501 diretamente à internet.
- Mantenha backups criptografados pelo sistema/disco e com acesso restrito.
- Execute pytest e Ruff antes de release.
- Importe somente dados obtidos legitimamente e respeite opt-out e finalidade.

Não é uma certificação de segurança nem substitui revisão dos dados usados no ambiente real.
