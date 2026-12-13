# PIX C6 para Magento 2 — cobrança Pix com QR Code no checkout

> Este repositório é documentação do módulo comercial `HEX_C6Pix`, versão 1.1.2, revisada em 13/12/2026. O código não é publicado aqui; a instalação é feita pelo pacote entregue ao cliente.

`versão 1.1.2` · `Magento 2.4.x` · `PHP 7.4+` · `licença proprietária`

## O problema

Loja sem Pix no checkout perde o cliente que quer pagar por transferência instantânea: ele escolhe boleto, que compensa em dia útil, ou fecha a compra em outro lugar. E quando a loja recebe Pix por chave estática, o valor não fica amarrado ao pedido, e a conciliação passa a ser conferência manual de extrato bancário contra pedido em aberto.

## O que o módulo faz

- Cria uma cobrança Pix por pedido na API do C6 Bank, com valor, identificador e vencimento próprios.
- Mostra o QR Code e o código Pix Copia e Cola na página de sucesso e no detalhe do pedido, no site e no admin.
- Grava `txid`, código Pix e data de vencimento nas informações de pagamento do pedido.
- Consulta o status de cada cobrança em aberto e, quando o Pix é pago, gera a fatura e notifica o cliente.
- Cancela o pedido quando a cobrança expira ou é devolvida pelo banco.

## Como a confirmação acontece

Não existe aviso do banco para dentro da loja. A confirmação é por consulta periódica: a tarefa agendada `c6pix_status_update` roda a cada minuto, pergunta ao C6 o status de cada cobrança em aberto e, quando o pagamento aparece, cria a fatura, deixa o pedido em processamento e registra no histórico a mensagem "Pagamento aprovado. Fatura gerada e cliente notificado."

Se a confirmação falhar, o pedido continua pendente com a cobrança em aberto: o cliente que pagou fica sem fatura até a execução seguinte da tarefa. Se o agendador do servidor não estiver ativo, nenhum pedido é confirmado sozinho e a conferência passa a ser manual — é a primeira coisa a verificar quando um Pix pago não aparece no pedido.

Nesta versão a tarefa foi corrigida: até a 1.1.1 a classe responsável estava declarada com grafia diferente da registrada no agendador e não era executada, o que impedia a confirmação automática.

## Compatibilidade

| Item | Situação |
| --- | --- |
| Magento | 2.4.x (usado em instalações 2.4.6-p10 e 2.4.6-p11) |
| PHP | 7.4 ou superior, conforme declarado no `composer.json` |
| Dependência externa | `endroid/qr-code ^4.6` |
| Módulos exigidos | Magento_Checkout, Magento_Store, Magento_Catalog |
| Interface de checkout | Luma e Knockout; a página de sucesso e o detalhe do pedido são templates do módulo |
| Hyvä | não verificado |
| Múltiplas lojas | não verificado |
| Pedido por cotação ou B2B | fora do escopo |
| Estorno automático pelo admin | não; veja a seção Estorno |

## Instalação

1. Enviar o pacote para o servidor e extrair em `app/code/HEX/C6Pix`.
2. `php bin/magento module:enable HEX_C6Pix`
3. `php bin/magento setup:upgrade`
4. `php bin/magento setup:di:compile`
5. `php bin/magento setup:static-content:deploy -f` quando o tema estiver em produção.
6. `php bin/magento cache:flush`

## Configuração

Caminho no admin: Lojas → Configuração → Vendas → Métodos de pagamento → **C6 Bank PIX - HEX Ecommerce**.

| Campo | O que preencher |
| --- | --- |
| Enabled | Ativa o método no checkout. Vem ligado por padrão. |
| Environment | Sandbox ou produção. Define a qual API o módulo se conecta. |
| Title | Nome do método exibido ao cliente. Padrão: Pagar com PIX - C6 Bank. |
| client_id | Identificador da aplicação fornecido pelo C6 Bank. |
| client_secret | Segredo da aplicação. Fica oculto no admin a partir desta versão. |
| Chave PIX | Chave Pix da conta que recebe os pagamentos. |
| Arquivo KEY | Certificado, no formato `.key`, enviado pelo banco. |
| Arquivo CRT | Certificado, no formato `.crt`, enviado pelo banco. |
| Identificação da loja | Texto que aparece na fatura do cliente depois do nome da loja. Limite de 200 caracteres. |
| Deadline for payment | Vencimento da cobrança: 15 minutos, 30 minutos (recomendado), 1 hora, 12 horas ou 24 horas. |
| Payment from Applicable Countries | Se o método vale para todos os países ou só para os selecionados. |
| Sort Order | Posição do método na lista de pagamento. Padrão 10. |

Os arquivos KEY e CRT são enviados pelo próprio admin e ficam fora da pasta pública do site.

## Erros e mensagens

| Mensagem | Significado | O que fazer |
| --- | --- | --- |
| `Erro de conexão.` | O checkout não conseguiu falar com a API do C6 Bank. | Conferir saída de rede do servidor, credenciais e ambiente selecionado. |
| `Falha a Criar Cobranca imediata: <resposta>` | A API recusou a criação da cobrança. | A resposta do banco vem na própria mensagem e indica o campo recusado. Conferir chave Pix, certificados e valor. |
| `Falha ao Consultar Cobranca imediata: <resposta>` | A consulta de status foi recusada. | Afeta a confirmação: enquanto durar, o pedido não sai de pendente. Conferir certificado e ambiente. |
| Pedido pendente com Pix pago | A cobrança foi paga no banco e a loja não soube. | Verificar se o agendador do servidor executa `c6pix_status_update` e se o log do módulo registra a consulta. |

O módulo grava o próprio log em `var/log/c6pix.log`, com os dados enviados e recebidos de cada chamada, útil para levar ao suporte do banco.

## Estorno

O método de pagamento não tem estorno pelo botão do pedido. A devolução é pedida pelo credit memo: ao gerar a nota de crédito, o módulo envia a devolução da cobrança ao C6 Bank. Devolução parcial não é suportada, e o estorno depende de a cobrança estar paga no banco.

## Perguntas frequentes

**O pedido ficou pendente, mas o cliente pagou. O que houve?**
A confirmação depende da consulta periódica. Verifique se o agendador do servidor está ativo e se `c6pix_status_update` aparece nas tarefas agendadas; depois confira o status da cobrança no extrato do banco.

**A cobrança pode ser paga depois de o pedido ser cancelado?**
O pedido é cancelado quando a cobrança expira ou é devolvida pelo banco. Pix feito depois do vencimento não é conciliado automaticamente: deve ser tratado como pagamento avulso e devolvido ou reaproveitado em novo pedido.

**Preciso liberar alguma porta ou endereço no firewall?**
Sim. O servidor precisa de saída HTTPS para a API do C6 Bank, em produção e em homologação.

**Funciona com mais de uma loja no mesmo Magento?**
Não verificado. A configuração é por escopo padrão do Magento, mas o cenário não foi homologado.

**O módulo guarda o código Pix do pedido?**
Sim. O código Copia e Cola e o identificador da cobrança ficam nas informações de pagamento do pedido, e continuam disponíveis no detalhe do pedido depois do checkout.

## Licença, suporte e onde comprar

Módulo comercial, com licença proprietária e suporte por 12 meses a partir da compra. Instalação, configuração e contratação: contato@hexcommerce.com.br. Falha de segurança tem canal e prazo próprios, descritos em `SECURITY.md`.

## Arquivos deste repositório

- `CHANGELOG.md` — o que mudou em cada versão.
- `SECURITY.md` — como reportar falha de segurança.
- `LICENSE.txt` — termos de uso.
