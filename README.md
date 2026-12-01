



# Atividade Individual 2 — Mensageria (Rota Vital)

Sistema simples de fila compatível com Amazon SQS para geração de guias de transporte do **Rota Vital**, usando um produtor e consumidores em Python (`boto3`).

## Caminho escolhido

**Caminho A — ElasticMQ local (Docker)**, rodando a fila localmente na porta `9324` sem precisar de conta na AWS.

## Pré-requisitos

- Docker Desktop rodando
- Python 3.12+
- Biblioteca `boto3`:

```bash
pip install -r requirements.txt
```

## Como rodar

1. **Subir o ElasticMQ no Docker:**

```bash
docker run --rm -d --name elasticmq -p 9324:9324 softwaremill/elasticmq-native
```

2. **Criar a fila `guias` com `VisibilityTimeout=15`:**

Com Python (`boto3`):

```bash
python -c "import boto3; sqs = boto3.client('sqs', endpoint_url='http://localhost:9324', region_name='us-east-1', aws_access_key_id='x', aws_secret_access_key='x'); print(sqs.create_queue(QueueName='guias', Attributes={'VisibilityTimeout': '15'})['QueueUrl'])"
```

*(Ou com AWS CLI v2, usando credenciais fictícias `x` e `--endpoint-url http://localhost:9324`.)*

3. **Rodar com 1 consumidor:**

Em um terminal:
```bash
python consumidor.py
```

Em outro terminal:
```bash
python produtor.py
```

4. **Rodar com 2 consumidores:**

Limpe a fila antes (opcional, para não sobrar a mensagem inválida do teste anterior):
```bash
python -c "import boto3; sqs = boto3.client('sqs', endpoint_url='http://localhost:9324', region_name='us-east-1', aws_access_key_id='x', aws_secret_access_key='x'); sqs.purge_queue(QueueUrl=sqs.get_queue_url(QueueName='guias')['QueueUrl'])"
```

Abra dois terminais rodando `python consumidor.py` e um terceiro rodando `python produtor.py`.

## Evidências

Os prints das execuções estão na pasta `evidencias/`:
- `evidencias/01-fila-criada.png` — container ElasticMQ no ar e fila `guias` criada.
- `evidencias/02-um-consumidor.png` — 1 consumidor processando as 20 guias e a mensagem inválida voltando a cada 15s.
- `evidencias/03-dois-consumidores.png` — 2 consumidores (PIDs diferentes) dividindo as 20 mensagens.

---

## Perguntas

### 1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?
Porque se ele apagasse a mensagem antes de processar e acontecesse algum erro no meio (ou o processo caísse), a mensagem já teria sumido da fila e aquele pedido seria perdido. Apagando só no final, garantimos que a mensagem só sai da fila quando a guia realmente foi processada; se falhar, ela continua na fila para ser tentada de novo.

### 2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz sobre ordem nas filas padrão?
Nos testes com dois consumidores, as 20 mensagens válidas se dividiram entre os dois processos (10 em um PID e 10 no outro). A ordem **não** foi mantida de forma rígida (em uma das execuções, por exemplo, a `G-R-003` foi processada só no final, depois da `G-R-020`). A documentação do SQS explica que filas padrão (*Standard*) fazem o melhor esforço para entregar na ordem em que foram enviadas, mas **não garantem ordenação** — mensagens podem chegar fora de ordem.

### 3. A fila padrão garante entrega pelo menos uma vez, e a mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como vocês o tornariam idempotente?
Isso exige que o consumidor consiga processar a mesma mensagem mais de uma vez sem causar efeito duplicado (por exemplo, sem gerar duas guias para a mesma requisição). Para tornar o consumidor idempotente, eu registraria o `requisicaoId` já processado em um banco de dados ou cache (com chave única). Antes de emitir a guia, o consumidor consulta se aquele `requisicaoId` já foi processado: se já existir, ele só ignora o processamento e apaga a mensagem da fila.

### 4. Expliquem o visibility timeout com o que viram na mensagem inválida. Para que serve uma DLQ?
Quando o consumidor lê uma mensagem, ela não é apagada na hora — ela apenas fica invisível para outros consumidores durante o tempo do `VisibilityTimeout` (15 segundos no nosso caso). Como a mensagem inválida não tinha `requisicaoId`, o consumidor caía no `except` e não chamava `delete_message`. Depois de 15 segundos, o timeout acabava, a mensagem voltava a ficar visível e era entregue novamente, com o `ApproximateReceiveCount` aumentando (`1`, `2`, `3`...). A **DLQ** (*Dead-Letter Queue*) serve para receber mensagens que falharam várias vezes seguidas (ao atingir um limite de tentativas, como `maxReceiveCount`), tirando a mensagem com erro do loop infinito da fila principal para que possa ser investigada depois.

### 5. No Rota Vital, qual a diferença entre o hospital chamar a emissão de guia diretamente (síncrono) e passar por uma fila (assíncrono)? O que se ganha e o que se perde?
No modelo **síncrono**, o hospital chama o serviço de guias e fica esperando a resposta na mesma hora; se o serviço estiver lento ou fora do ar, o hospital trava ou recebe erro. No modelo **assíncrono** com fila, o hospital apenas publica o pedido na fila e já segue funcionando, enquanto os consumidores processam em segundo plano.
- **O que se ganha:** desacoplamento entre os serviços, mais resiliência (os pedidos não se perdem se o consumidor cair) e facilidade para escalar subindo mais consumidores em paralelo.
- **O que se perde:** a resposta não volta na hora na mesma requisição (o sistema precisa consultar o status depois ou ser avisado), além de aumentar um pouco a complexidade da infraestrutura (lidar com fila, idempotência e monitoramento de falhas).

---

## Video:
https://github.com/user-attachments/assets/3e05e552-1021-4081-971c-a55c1c8a1f6b

## Uso de IA

Em conformidade com a política **PO-CESAR-021**:
- **Ferramenta:** assistente de IA gemini.
- **Finalidade:** utilizada apenas para revisão de texto e conferência conceitual das respostas no `README.md`.
- **Como foi validado:** todas as execuções e testes foram feitos localmente contra o container do ElasticMQ no Docker, verificando na prática a criação da fila `guias`, o envio das 21 mensagens, a divisão entre dois consumidores e a reentrega da mensagem inválida após o `VisibilityTimeout` de 15 segundos.
