# Java 25 (LTS, set/2025)

Inclui tudo do 21, mais os recursos finalizados em 22–25. Versão recomendada para projetos novos.

## Variáveis e patterns sem nome `_` (JEP 456, final no 22)

```java
case Declined(_) -> "recusado";
try { ... } catch (NumberFormatException _) { return defaultValue; }
map.forEach((_, value) -> process(value));
for (var _ : batch) counter++;
```
Deixa explícito que o valor é ignorado de propósito e silencia linters.

## Flexible constructor bodies (JEP 513, final no 25)

Permite código **antes** de `super(...)`/`this(...)` — desde que não use `this`:

```java
public PositiveAmount(BigDecimal value) {
    if (value.signum() <= 0) throw new IllegalArgumentException("must be positive");
    super(value);                        // validação antes de construir o pai
}
```
Elimina métodos estáticos auxiliares só para validar argumentos do `super`.

## Scoped values (JEP 506, final no 25)

Substituto imutável e com escopo para `ThreadLocal`, ideal com virtual threads:

```java
static final ScopedValue<RequestContext> CONTEXT = ScopedValue.newInstance();

ScopedValue.where(CONTEXT, ctx).run(() -> handler.handle(request));
// em qualquer ponto abaixo na pilha:
var tenant = CONTEXT.get().tenantId();
```
- Sem vazamento (não precisa de `remove()`), sem mutação, herdado por subtarefas de structured concurrency.
- Use para contexto de requisição (tenant, usuário, correlação). Mantenha `ThreadLocal` só onde frameworks exigem.

## Stream gatherers (JEP 485, final no 24)

Operações intermediárias customizadas:

```java
List<List<Event>> batches = events.stream().gather(Gatherers.windowFixed(100)).toList();
var running = values.stream().gather(Gatherers.scan(() -> 0, Integer::sum)).toList();
var results = ids.stream().gather(Gatherers.mapConcurrent(16, client::fetch)).toList(); // virtual threads, concorrência limitada
```
`windowFixed`, `windowSliding`, `fold`, `scan`, `mapConcurrent` resolvem casos que antes exigiam loops ou bibliotecas.

## Module import declarations (JEP 511, final no 25)

`import module java.base;` importa todos os pacotes exportados do módulo. Útil em scripts, protótipos e testes; **em código de produção prefira imports explícitos** (clareza e menos ambiguidade de nomes como `List`).

## Compact source files e instance main (JEP 512, final no 25)

```java
void main() {
    IO.println("Hello");
}
```
Para scripts, ferramentas e ensino (`java Script.java`, multi-arquivo desde o 22). Não muda a estrutura de aplicações.

## Plataforma e desempenho
- **Virtual threads sem pinning em `synchronized`** (JEP 491, 24): o principal risco do 21 desaparece; não é mais necessário trocar `synchronized` por `ReentrantLock` por causa de virtual threads.
- **AOT cache** (Project Leyden; JEPs 483/514/515): startup e warm-up mais rápidos.
  ```
  java -XX:AOTCacheOutput=app.aot -jar app.jar   # execução de treino
  java -XX:AOTCache=app.aot -jar app.jar         # produção
  ```
- **Compact object headers** (JEP 519, produto no 25): `-XX:+UseCompactObjectHeaders` reduz memória do heap; avalie com carga real.
- Generational Shenandoah (JEP 521) em produto; ZGC só generational (modo não generational removido no 24).
- JFR: profiling por tempo de CPU (experimental, JEP 509) e method timing/tracing (JEP 520).
- Key Derivation Function API (JEP 510); ML-KEM e ML-DSA pós-quânticos (24).
- Foreign Function & Memory API final (JEP 454, 22): substitui JNI e `sun.misc.Unsafe` para memória off-heap.
- Comentários de documentação em Markdown (`///`, JEP 467, 23).

## Mudanças que afetam migração do 21
- **Security Manager desabilitado permanentemente** (JEP 486, 24).
- Warnings para uso de JNI e métodos de memória de `sun.misc.Unsafe` (JEPs 472, 498) — prepare `--enable-native-access` e atualize libs.
- Porta x86 32-bit removida (JEP 503).
- ZGC não generational removido.

## Em preview/incubação no 25 — NÃO usar em produção
Primitive types em patterns (JEP 507), structured concurrency (JEP 505), stable values (JEP 502), PEM encodings (JEP 470), Vector API (incubator, JEP 508).
