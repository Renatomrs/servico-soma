# Microserviço de Soma — Calculadora Distribuída (A3)

Microserviço **independente** que resolve **apenas a operação de soma**. Faz parte
do sistema distribuído da Calculadora A3: roda no seu próprio container Docker, em
sua própria máquina, e se comunica com o servidor central por **HTTP**.

- **Porta:** `4001`
- **Endpoints:**
  - `GET /api/operar?a=NUMERO&b=NUMERO` → executa a soma
  - `GET /api/health` → verificação de saúde

## Como rodar (Docker CLI)

```bash
git clone https://github.com/Renatomrs/servico-soma.git
cd servico-soma
docker build -t soma .
docker run -d --name soma -p 4001:4001 soma

docker ps              # confirmar que está rodando
hostname -I            # descobrir o IP desta máquina (informe ao servidor central)
```

## Testar

```bash
curl "http://localhost:4001/api/operar?a=10&b=5"
# {"servico":"soma","operacao":"+","a":10,"b":5,"resultado":15}
```

## Parar / religar (tolerância a falhas)

```bash
docker stop soma     # o servidor central passa a marcar este serviço como offline
docker start soma    # volta ao ar
```

> Sistema completo: https://github.com/Renatomrs/calculadora-distribuida
