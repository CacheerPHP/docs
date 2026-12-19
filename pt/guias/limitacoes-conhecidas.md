# Limitações conhecidas

Estes são os compromissos documentados do CacheerPHP 6, para que possa planear em função deles. Nenhum deles é um erro. O que cada capacidade garante, e como falha, está em [Stores e capacidades](../api/drivers.md).

## Invalidação por escopo e por tag

- No `FileStore`, limpar um escopo ou uma tag percorre o diretório do próprio store: o custo é proporcional ao número de entradas, não constante. Nunca toca em ficheiros fora do diretório configurado.
- Os índices de tags são metadados de melhor esforço. Limpar uma tag cuja chave já expirou não faz nada e não é um erro. Use tags para invalidar grupos de entradas, não para listar um conjunto garantidamente completo.
- Uma tag mantém o registo de uma chave depois de a chave expirar. Se essa chave nunca voltar a ser escrita, apagada ou limpa, o registo fica até ao próximo `clear()` ou à próxima limpeza da tag.
- O `DatabaseStore` guarda escopos e tags em colunas de 255 caracteres. Um caminho de escopo (segmentos unidos por `/`) ou uma tag mais longos são rejeitados antes de qualquer escrita: `InvalidScopeException` para escopos, `InvalidArgumentException` para tags. Uma tag com escopo inclui o escopo, que conta para o limite. Isto aplica-se a todos os drivers, incluindo o SQLite. Os nomes de locks não têm limite.

## A memória do processo é limitada pela idade, não pelo tamanho

- O `TieredStore` remove regularmente as cópias L1 expiradas, mas mantém as cópias válidas até `l1MaxTtl` (60 segundos por omissão), sem limite de entradas nem de bytes. Um worker que escreve muitos valores grandes e distintos nesse intervalo mantém-nos todos; reduza o `l1MaxTtl` nesses casos. Veja [Cache em camadas](./cache-em-camadas.md).
- Um `ArrayStore` usado sozinho só liberta uma entrada expirada quando ela é lida ou quando se chama `prune()`.

## A resiliência é por processo

- O `ResilientStore` guarda em memória o disjuntor e o registo das escritas feitas durante uma falha. Cada worker abre, recupera e reconcilia por si. Um worker que reinicia durante uma falha esquece as escritas desse período, pelo que, depois da recuperação, o primário pode servir valores alterados ou apagados durante a falha até expirarem. Veja [Store resiliente](./store-resiliente.md).
- Os contadores e os locks ficam indisponíveis enquanto o primário está em baixo, por desenho: falham em vez de fingir que são atómicos.

## A atomicidade depende do store

- Os contadores e o compare-and-swap do `ArrayStore` são atómicos apenas dentro de um processo. É uma cache por pedido, não estado partilhado.
- O `FileStore` serializa as operações atómicas com um ficheiro de lock por chave: seguro entre processos no mesmo servidor, não entre servidores.
- Atomicidade e locks entre servidores exigem um store partilhado, `DatabaseStore` ou `RedisStore`. Em vez de fingir uma garantia que um store não consegue dar, o CacheerPHP lança `UnsupportedCapabilityException`.

## Stale-while-revalidate precisa de um valor guardado

- O `flexible()` só serve um valor desatualizado enquanto ainda existir um guardado. A sua janela de validade alargada é também o TTL máximo da entrada; quando a entrada desaparece, a chamada seguinte recalcula de forma síncrona.
- Uma atualização adiada corre através do executor configurado. O executor por omissão atualiza no mesmo pedido; uma atualização verdadeiramente "depois da resposta" precisa de um `DeferredExecutor` adequado. Veja [Stale-while-revalidate](./stale-while-revalidate.md).
- O `AfterResponseDeferredExecutor` executa a sua fila no encerramento. Um worker de longa duração tem de chamar `flush()` depois de cada pedido ou tarefa; caso contrário, as atualizações em fila esperam até o worker terminar.
- Uma chave tem uma única atualização pendente de cada vez apenas enquanto dura o lease de 30 segundos do lock de atualização; uma atualização em fila há mais tempo pode ser agendada de novo por outro worker. Os stores sem locks não conseguem evitar agendamentos repetidos, mas cada atualização em fila verifica primeiro se o valor ainda está fresco, pelo que só a primeira recalcula.

## Os dados em cache da v5 não são lidos

A v6 não lê entradas escritas pela v5: os formatos de armazenamento são diferentes. Uma atualização começa com a cache vazia, num espaço de chaves novo. Veja a secção 5 do [guia de migração](../atualizacao/index.md).

## Encriptação e compressão são opcionais

- O pipeline de armazenamento por omissão não encripta nem comprime. Ative o AES-256-GCM (`ext-openssl`) e o gzip (`ext-zlib`) explicitamente. Nunca guarde segredos num store sem encriptação. Veja [Criptografia e compressão](./criptografia-e-compressao.md).
- Ativar a encriptação numa cache existente exige limpá-la, ou usar um espaço de chaves novo: um pipeline com encriptação rejeita as entradas em texto simples com `UnsupportedEnvelopeException`, em vez de confiar nelas.
- Sem encriptação, o backend é de confiança. O `PhpSerializer` aceita todas as classes por omissão, por isso quem conseguir escrever num backend partilhado pode plantar objetos que são desserializados na leitura. Restrinja-o com `new PhpSerializer(allowedClasses: false)`, ou ative a encriptação.

## A observabilidade regista apenas metadados

- Os eventos, as métricas e o subscritor de logging nunca capturam valores da cache por omissão. O `InstrumentedStore` só os captura quando o ativa com um redator, o que se destina a depuração, não a produção. Veja [Observabilidade](./observabilidade.md).
- A telemetria é de melhor esforço: um listener ou dispatcher que falhe é ignorado, por isso nunca altera o resultado de uma operação de cache.
- O tamanho dos eventos (`bytes`) é indicado apenas para strings e escalares. Arrays e objetos indicam `null`, a menos que a captura de valores esteja ativa, porque medi-los obrigaria a serializar cada valor em cada chamada.
- Um `deleteMany()` nativo instrumentado devolve um único resultado para todo o lote, pelo que cada evento de remoção por chave leva esse resultado partilhado.

## Cobertura de serviços

MySQL/MariaDB, PostgreSQL e Redis (através do `predis` e da `ext-redis`) são verificados na CI, onde um serviço indisponível faz falhar a tarefa. Localmente, essas suites de testes são ignoradas quando o serviço não está em execução; o SQLite corre em memória em todo o lado.
