# Lambda-Function-e-S3
Tarefas automatizadas com Lambda Function e S3
O Amazon S3 (armazenamento de arquivos) atua como um gatilho de eventos. Quando você faz o upload ou modifica um arquivo no S3 (o evento), ele automaticamente dispara uma AWS Lambda Function.

A Lambda Function é um pedaço de código serverless (sem servidor) que executa sua lógica de negócio (como redimensionar uma imagem, ler um arquivo CSV, ou enviar uma notificação) sem que você precise gerenciar nenhuma infraestrutura.
Resumindo o fluxo:

S3: Recebe um arquivo (o evento).
Lambda: É acionada pelo S3.
Ação: O código da Lambda processa o arquivo.

Automação Serverless: AWS Lambda + S3 Kit
Este repositório é dedicado à consolidação de conhecimentos em tarefas automatizadas, utilizando a arquitetura serverless mais fundamental da AWS: Amazon S3 como trigger (gatilho) e AWS Lambda para o processamento de eventos.
