# AGENTS.md — Regras para agentes e contribuidores

Complementa o [CLAUDE.md](CLAUDE.md) (arquitetura, comandos, estilo). Este
arquivo é herdado por todo projeto derivado do template.

## Testes: o mais rápidos possíveis, sem gargalos

**Teste lento é bug.** A suíte inteira precisa ser rápida o bastante para rodar
a cada save. Todo teste novo ou alterado deve respeitar as regras abaixo.

### Orçamento de tempo
- Suíte completa (unit, sem cache): **< 5 s** depois de compilada.
- Por teste: **< 100 ms**. Por pacote: **< 1 s** de execução.
- Acima disso: otimize a causa raiz, divida o teste ou remova-o se for
  redundante (justifique no PR). Nunca marque com `t.Skip` para ganhar tempo.

### Regras concretas
1. **Proibido `time.Sleep` real** e polling por tempo. Use canais, `sync.WaitGroup`,
   relógio injetável (fake clock) ou intervalos mínimos (ex.: `time.Nanosecond`).
2. **Proibida rede externa** e serviços reais (Kafka, SMTP, HTTP de terceiros)
   em testes unitários. Use mocks (`make generate`), `httptest` e fakes.
3. **Setup no menor escopo possível.** Custo caro (migração, conexão, chave
   JWT/RSA) é feito uma vez por processo (`TestMain`/`sync.Once`), nunca por
   teste. Em testes com banco, use transação com rollback por teste em vez de
   recriar o schema.
4. **Paralelismo por padrão:** `t.Parallel()` no topo de todo teste e subteste
   (o linter `tparallel` cobra). Exceção: testes que usam `t.Setenv` ou
   alteram globais (ex.: `config.EnvironmentVariables`) — ficam seriais e devem
   restaurar o valor com `t.Cleanup`. Prefira injetar dependências a mutar globais.
5. **bcrypt barato em teste:** `entity.GeneratePassword` usa `bcrypt.MinCost`
   quando `testing.Testing()` é verdadeiro (custo de produção ~60 ms por hash).
   Nunca fixe hashes de custo 10 em fixtures; use `entity.GeneratePassword` ou o
   erro sentinela (`bcrypt.ErrMismatchedHashAndPassword`).
6. **Nunca `TRUNCATE`/`DROP`/`DELETE` sem `WHERE` em tabelas compartilhadas** nem
   em bancos de desenvolvimento. Teste com banco usa schema/DB efêmero ou
   transação revertida. Postgres de teste: `synchronous_commit=off` e `fsync=off`.
7. **Intervalos e timeouts de produção não entram em testes:** torne-os
   parâmetros (construtor/opção) e passe valores curtos no teste.
8. Sem retries/backoff reais: injete a política e use zero espera.

### Como medir
```bash
make up
make test            # gotestsum, com cache do Go
make test-slowest    # sem cache (-count=1) e lista os 15 testes mais lentos
make sh app          # e dentro: go test -count=1 -race ./...
```
Sempre meça com `-count=1` (o cache esconde o custo real). O cache de
compilação do Go persiste no volume `go-build-cache` do compose de dev; sem ele,
cada recriação do container recompila tudo (CGO/librdkafka, ~70 s). Se o
`make test` ficou lento, rode `make test-slowest` antes de mexer em qualquer outra coisa.

### Checklist de PR
- [ ] `make test-slowest`: nenhum teste novo acima de 100 ms.
- [ ] Sem sleep real, sem rede externa, sem setup repetido por teste.
- [ ] `t.Parallel()` aplicado (ou motivo registrado em comentário).
- [ ] Testes removidos/divididos justificados na descrição do PR.
