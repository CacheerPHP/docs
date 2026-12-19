# Novidades da 6.1

O CacheerPHP 6.1 torna a cache mais fácil de observar e mais rápida em operações em lote, em single-flight e em workers de longa duração. Mantém a API da 6.0: atualize dentro da restrição `^6.0` com `composer update silviooosilva/cacheer-php`.

As versões 6.1.0 e 6.1.1 foram lançadas a 31 de outubro de 2026. Consulte as [versões no GitHub](https://github.com/CacheerPHP/CacheerPHP/releases) para o registo completo de alterações.

## Observabilidade

- **Os eventos levam o seu contexto.** O `CacheEvent` tem três novas propriedades opcionais: `scope` (o escopo da chave como caminho, `''` para o escopo raiz), `ttl` (o `Ttl` definido por uma escrita) e `operation` (`get`, `set`, `touch`, `increment`, `tag`, `clearTag`, `clearScope`, …). Cada uma é `null` quando não é indicada, para distinguir "desconhecido" do escopo raiz ou de um TTL sem expiração. A instrumentação custa cerca de 0,1 µs a mais por operação; as caches sem telemetria ficam iguais.
- **Tempo dos loaders.** Um novo evento `CacheEventType::Computed` indica quanto tempo demorou cada loader, com `operation` igual a `remember` ou `flexible`. Um loader que lança uma exceção não indica nada.
- **O failover fica visível.** O `ResilientStore` aceita um `EventDispatcher` opcional e emite `CircuitOpened`, `FallbackServed`, `Reconciled` e `CircuitClosed`. O `Cacheer::resilient()` liga a telemetria quando esta tem listeners. Veja [Store resiliente](../guias/store-resiliente.md).
- **Nomes de store consistentes.** Os eventos de valor desatualizado servido e de lock disputado indicam agora o mesmo store que os hits e misses da mesma chave.

Se fizer `match` exaustivo sobre `CacheEventType`, acrescente um ramo para os cinco novos casos.

## Desempenho

- **Lotes no Redis numa só ida e volta.** O `setMany()` e o `deleteMany()` executam um script por cada bloco de 500 entradas, em vez de uma ida e volta por entrada. O `getMany()` já usava um único `MGET`.
- **Lotes na base de dados numa só consulta.** O `getMany()` lê cada bloco de 500 chaves com uma consulta `IN`, em vez de um `SELECT` por chave: 100 chaves no MySQL por TCP passaram de 4,14 ms para 0,61 ms nas nossas medições. O `setMany()` escreve cada bloco de 100 entradas com um único upsert de várias linhas, dentro da mesma transação.
- **Menos idas e voltas no `remember()`.** Quem obtém o lock de single-flight de imediato calcula o valor sem voltar a ler a chave. Quem teve de esperar continua a reler e usa o valor do outro worker. Veja [Remember, single-flight e locks](../guias/remember-e-locks.md).
- **Memória L1 limitada em workers de longa duração.** O `TieredStore` remove agora as cópias L1 expiradas durante leituras e escritas, no máximo uma vez por intervalo de verificação de geração e sem chamar o L2. Antes, um worker que usasse muitas chaves distintas mantinha as cópias expiradas até cada chave voltar a ser lida. Veja [Cache em camadas](../guias/cache-em-camadas.md).
- **Monitorização mais barata.** O tamanho dos eventos já não serializa todos os valores: o tamanho de uma string é calculado diretamente, e arrays e objetos indicam um tamanho desconhecido (`null`), a menos que a captura de valores esteja ativa. Um hit monitorizado sobre um array de 500 linhas custava 36,9 µs antes desta alteração, contra 0,70 µs sem monitorização.
- **Um caminho crítico mais leve.** Chaves e escopos constroem a sua identidade uma única vez, e os envelopes são lidos com uma cópia do conteúdo em vez de duas.

## 6.1.1: entradas de idade desconhecida

O `CacheEntry::hit()` aceita uma data de criação `null`, para stores personalizados cujo backend não regista quando uma entrada foi escrita. O `flexible()` nunca trata essa entrada como fresca: recalcula em vez de servir dados de idade desconhecida. Os stores incluídos registam sempre a data de criação, por isso nada muda para eles. Veja [Escrever um store personalizado](../guias/stores-personalizadas.md).
