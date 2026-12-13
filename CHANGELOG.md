# Registro de mudanças — HEX_C6Pix

## 1.1.2 — 2026-12-13

Correções de funcionamento e de exposição de credencial.

- Corrigido o namespace da classe da tarefa agendada: a grafia divergente impedia a execução de `c6pix_status_update` e, com ela, a confirmação automática do Pix.
- Corrigida a captura de exceções nas chamadas à API: a exceção genérica não era capturada e a mensagem amigável do checkout não era exibida.
- O campo `client_secret` passou a ser exibido como senha no admin, em vez de texto aberto.

## Versões anteriores

As versões 1.0.0 e 1.1.1 não possuem registro de mudanças. A 1.1.1 é a base desta versão.
