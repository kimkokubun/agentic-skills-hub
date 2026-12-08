# Java 21 (LTS, set/2023)

Inclui tudo do 17, mais os recursos finalizados em 18–21.

## Pattern matching para `switch` (JEP 441) + record patterns (JEP 440)

```java
String describe(PaymentResult r) {
    return switch (r) {
        case Approved(var code)                       -> "ok " + code;
        case Declined(var reason) when reason.startsWith("FRAUD") -> "fraude";
        case Declined d                               -> "recusado: " + d.reason();
        case Pending(var at)                          -> "tentar em " + at;
    };   // sem default: exaustivo sobre a interface sealed
}
```
- Com `sealed`, **não coloque `default`**: adicionar um novo subtipo quebra a compilação em todos os switches — é o objetivo.
- Guardas com `when`; ordene casos do mais específico para o mais geral (o compilador acusa dominância).
- `case null ->` permite tratar null explicitamente; sem ele, `switch` lança NPE.
- Record patterns aninhados desestruturam: `case Line(Point(var x1, var y1), Point p2) -> ...`.
- Substitui o padrão Visitor na maioria dos casos ("data-oriented programming").

## Virtual threads (JEP 444)

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    var futures = ids.stream().map(id -> executor.submit(() -> client.fetch(id))).toList();
    for (var f : futures) results.add(f.get());
}
```
- Para cargas **I/O-bound** com muita concorrência; não aceleram CPU-bound.
- **Não faça pool** de virtual threads; crie uma por tarefa. Limite concorrência com `Semaphore` (ou pool de conexões), não com tamanho de pool.
- **Pinning no 21:** bloqueio de I/O dentro de `synchronized` prende a thread carrier. A Netflix relatou travamentos em produção por isso. Em 21: troque `synchronized` em caminhos com I/O por `ReentrantLock`; monitore com JFR `jdk.VirtualThreadPinned`. Corrigido no 24 (JEP 491) → considere ir para 25.
- `ThreadLocal` funciona, mas milhões de threads × valores pesados = memória; evite caches em `ThreadLocal`.
- Spring Boot 3.2+: `spring.threads.virtual.enabled=true`.

## Sequenced collections (JEP 431)

```java
var first = list.getFirst();      // em vez de list.get(0)
var last  = list.getLast();       // em vez de list.get(list.size() - 1)
var rev   = deque.reversed();     // view reversa
linkedHashMap.firstEntry(); linkedHashMap.pollLastEntry();
```
Atenção: `getFirst()` em lista vazia lança `NoSuchElementException` (não retorna null).

## Outras adições úteis
- `Math.clamp(value, min, max)`; `StringBuilder.repeat`; `String.indexOf(ch, from, to)`; `String.splitWithDelimiters`.
- `Character.isEmoji` e afins.
- Generational ZGC (JEP 439): `-XX:+UseZGC -XX:+ZGenerational` para heaps grandes e baixa latência (generational vira padrão no 23).
- Key Encapsulation Mechanism API (JEP 452).
- `HttpClient` e `ExecutorService` são `AutoCloseable` (19+/21).

## Mudanças de 18–21 que afetam migração do 17
- **UTF-8 como charset padrão** (JEP 400, 18): código que dependia do charset do SO (ex.: Windows-1252) muda de comportamento. Teste leitura/escrita de arquivos sem charset explícito.
- **Finalização deprecated for removal** (JEP 421, 18).
- `Thread.stop/suspend/resume` lançam `UnsupportedOperationException` (20).
- Carregamento dinâmico de agentes emite warning (JEP 451): ferramentas como Mockito inline/ByteBuddy devem ser carregadas como `-javaagent` em testes.
- `new URL(String)` deprecated (20) → use `URI.create(...).toURL()`.
- Construtores `Locale(...)` deprecated (19) → `Locale.of(...)`.

## Em preview no 21 — NÃO usar em produção
String Templates (retirado depois), unnamed patterns `_` (final no 22), structured concurrency, scoped values (final no 25), unnamed classes/instance main.
