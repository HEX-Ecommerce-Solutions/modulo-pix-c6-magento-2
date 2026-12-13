# HEX_C6Pix — PIX do C6 Bank para Magento 2

| | |
| --- | --- |
| Módulo | `HEX_C6Pix` |
| Versão | 1.1.0 |
| Compatibilidade | Magento Open Source / Adobe Commerce 2.4.x |
| PHP | 7.4 ou superior |
| Licença | Comercial, proprietária |

Método de pagamento PIX para o checkout do Magento 2 usando a API BaaS do C6 Bank. O QR Code e o código copia-e-cola são gerados no momento em que o pedido é criado, e o status é conciliado automaticamente, sem intervenção no painel.

## O que o módulo faz

- Adiciona o método de pagamento `c6pix` ao checkout, com o título padrão "Pagar com PIX - C6 Bank".
- Gera o QR Code e o código copia-e-cola no ato da criação do pedido.
- Mostra o QR Code na página de sucesso do checkout, no e-mail e na visualização do pedido no painel.
- Concilia o pagamento por cron, consultando a API do banco.
- Fatura o pedido automaticamente quando o pagamento é confirmado.
- Estorna pela nota de crédito do pedido, com chamada de devolução ao banco.
- Suporta múltiplas lojas, com credenciais por escopo.
- Restringe o método por país e por loja, pelas opções padrão do Magento.

## Como o pagamento é confirmado

A confirmação é feita por cron, não por webhook. O job consulta o banco periodicamente e atualiza o pedido quando o PIX é pago. Isso significa que o intervalo entre o pagamento e o pedido faturar depende da frequência do cron da loja.

O cron padrão do Magento roda a cada minuto. Loja com cron configurado em intervalo maior terá a confirmação proporcionalmente mais lenta.

## Requisitos

- Magento Open Source ou Adobe Commerce 2.4.x
- PHP 7.4 ou superior
- Conta habilitada na API BaaS do C6 Bank, com `client_id`, `client_secret` e chave PIX
- Certificado e chave do banco, nos formatos CRT e KEY
- Cron do Magento em execução

## Instalação

O módulo é distribuído como pacote fechado, em ZIP. A instalação é manual:

1. Descompacte o conteúdo em `app/code/HEX/C6Pix/`.
2. Execute, na raiz da instalação:

```
php bin/magento module:enable HEX_C6Pix
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy -f
php bin/magento cache:flush
```

3. Em modo produção, gere o conteúdo estático e reinicie o PHP-FPM antes de liberar a loja.

## Configuração

Painel em Lojas → Configuração → Vendas → Métodos de pagamento → C6 Bank PIX - HEX Ecommerce.

| Campo | O que é |
| --- | --- |
| Enabled | Liga ou desliga o método no checkout |
| Environment | Produção ou sandbox |
| Title | Nome exibido ao cliente no checkout |
| Client ID | Identificador da aplicação fornecido pelo banco |
| Client Secret | Segredo da aplicação fornecido pelo banco |
| Chave PIX | Chave PIX que recebe os pagamentos |
| Arquivo KEY | Chave privada do certificado, em formato PEM |
| Arquivo CRT | Certificado público, em formato PEM |
| Identificação da loja | Texto que aparece na cobrança |
| Deadline for payment | Validade da cobrança PIX |
| Specific Country | Restringe o método aos países selecionados |
| Sort Order | Posição do método entre os demais |

Os arquivos de certificado são enviados pelo próprio painel. O módulo grava em diretório protegido, fora do acesso público.

## Estorno

O estorno é feito pela nota de crédito do pedido. O módulo envia a devolução ao banco e registra o retorno no histórico do pedido. Devolução parcial é suportada até o valor total pago.

## Solução de problemas

| Sintoma | Causa provável | Correção |
| --- | --- | --- |
| QR Code não aparece no checkout | Credenciais inválidas ou ambiente errado | Conferir Client ID, Client Secret e Environment |
| Pedido não fatura depois do pagamento | Cron parado ou intervalo longo | Conferir o cron do Magento e o job de conciliação |
| Erro de certificado na chamada ao banco | CRT ou KEY no formato errado | Reenviar os arquivos em PEM |
| Método não aparece no checkout | Método desabilitado ou país não permitido | Conferir Enabled e Specific Country |

## Licença e suporte

Módulo proprietário, distribuído sob licença comercial. O código não é público e não pode ser redistribuído. Suporte e atualizações por 12 meses a contar da compra, salvo condição diversa em contrato.

Contato: contato@hexcommerce.com.br
