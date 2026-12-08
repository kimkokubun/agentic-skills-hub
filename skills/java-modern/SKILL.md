---
name: java-modern
description: Use ao escrever, revisar ou migrar código Java em projetos com Java 17, 21 ou 25 (LTS) — records, sealed types, pattern matching, switch expressions, virtual threads, sequenced collections, scoped values, stream gatherers, imutabilidade, Optional, null safety, exceções, concorrência e migração entre versões LTS.
---

# Java Moderno (17 · 21 · 25)

## Passo 1: descubra a versão alvo

Antes de sugerir qualquer recurso, verifique a versão do projeto:
- Maven: `<maven.compiler.release>` / `<java.version>` / `<release>` do compiler plugin
- Gradle: `java { toolchain { languageVersion = JavaLanguageVersion.of(N) } }`
- `.java-version`, `.sdkmanrc`, `Dockerfile` (imagem base)

**Nunca use recurso acima da versão alvo**, nem recursos em *preview* em código de produção (exigem `--enable-preview` e podem mudar ou ser removidos — String Templates foi retirado após dois previews).

Detalhes por versão (leia só o arquivo relevante):
- [references/java-17.md](references/java-17.md) — baseline: records, sealed, pattern matching em `instanceof`, switch expressions, text blocks
- [references/java-21.md](references/java-21.md) — virtual threads, pattern matching em `switch`, record patterns, sequenced collections
- [references/java-25.md](references/java-25.md) — scoped values, stream gatherers, `_`, flexible constructors, module imports, compact source files, fim do pinning
- [references/migration.md](references/migration.md) — 17 → 21 → 25: quebras e checklist

## Princípios que valem em qualquer versão

### Modelagem
- **Imutável por padrão.** `record` para dados, campos `final`, coleções `List.of`/`Map.of`/`List.copyOf` (cópias defensivas no construtor compacto).
- **Tipos fazem o trabalho:** value objects (`record Email(String value)`) em vez de `String` solta; `enum` em vez de constantes `int`/`String`.
- **Hierarquias fechadas com `sealed`** + `switch` exaustivo (21+) em vez de `instanceof` em cascata ou visitor.
- Herança de implementação só para hierarquias projetadas para isso; prefira composição.

### Null safety
- Não retorne `null` para coleções (retorne vazia) nem para "ausência" em API pública (use `Optional`).
- `Optional` **só como retorno**. Nunca como campo, parâmetro ou elemento de coleção. Nunca `optional.get()` sem checagem — use `orElseThrow()`, `map`, `orElse`.
- Anote APIs com **JSpecify** (`@NullMarked` no pacote, `@Nullable` nas exceções) e verifique com NullAway/Error Prone. Spring 7 / Boot 4 já adota JSpecify.
- Valide argumentos na borda: `Objects.requireNonNull(x, "x")`.

### Exceções
- Exceções unchecked para erros de programação e de domínio; checked só quando o chamador pode realmente se recuperar.
- Nunca engula exceção (`catch (Exception e) {}`); nunca `catch (Throwable)` fora de infraestrutura. Preserve a causa: `throw new DomainException("...", e)`.
- `try-with-resources` para todo `AutoCloseable` (inclui `ExecutorService` desde o 19).
- Não use exceções para controle de fluxo.

### Coleções e streams
- Streams para transformação declarativa; loop simples quando há efeitos colaterais, `break` antecipado ou lógica complexa. Legibilidade > esperteza.
- `Stream.toList()` (16+) retorna lista **imutável** — prefira a `collect(Collectors.toList())`.
- Sem `parallelStream()` por padrão: só com medição, dados grandes e operações CPU-bound sem estado compartilhado.
- Prefira interfaces nos tipos declarados (`List`, `Map`), implementações só na construção.

### Strings, datas, números
- `java.time` sempre (`Instant` para timestamps, `LocalDate` para datas de calendário, `ZonedDateTime` só com fuso explícito). Nunca `Date`/`Calendar`/`SimpleDateFormat`.
- Dinheiro em `BigDecimal` (construa com `new BigDecimal("0.10")` ou `BigDecimal.valueOf`, nunca `new BigDecimal(0.1)`) ou em centavos `long`.
- Charset explícito em I/O legado; desde o 18 o padrão é UTF-8.
- Text blocks para SQL/JSON/HTML multilinha.

### `var`
- Use quando o tipo é óbvio pelo lado direito (`var orders = new ArrayList<Order>()`); evite quando esconde o tipo (`var x = service.process()`).

### Concorrência
- Nunca crie `Thread` manualmente em código de aplicação; use `ExecutorService` (com try-with-resources) ou virtual threads (21+).
- Prefira imutabilidade e confinamento a locks. Use `java.util.concurrent` (`ConcurrentHashMap`, `AtomicLong`, `CompletableFuture`) em vez de `synchronized` + `wait/notify`.
- Contexto por requisição: `ThreadLocal` sempre com `remove()` em `finally`; em 25+, prefira `ScopedValue`.
- `CompletableFuture` sempre com executor explícito em código de servidor (o `commonPool` é compartilhado).

### Igualdade e objetos
- `record` resolve `equals`/`hashCode`/`toString`. Em classes, implemente os três juntos ou nenhum.
- Não sobrescreva `finalize` (deprecated for removal); use `Cleaner` ou try-with-resources.
- `toString` sem dados sensíveis (sobrescreva em records com senha/token).

## Ferramentas (CI)

- Compile com `--release N` e `-Xlint:all -Werror` (ajuste exceções conscientemente).
- Error Prone + NullAway; formatação com Spotless (Google Java Format ou Palantir).
- OpenRewrite para migrações (`org.openrewrite.java.migrate.UpgradeToJava21`, `UpgradeToJava25`) e modernização automática.
- `jdeprscan` e `jdeps --jdk-internals` antes de cada upgrade.
- JFR habilitado em produção para diagnóstico.

## Checklist de revisão

- [ ] Nenhum recurso acima da versão alvo nem em preview
- [ ] Dados como `record`; hierarquias fechadas com `sealed`
- [ ] `Optional` só em retorno; APIs anotadas com JSpecify
- [ ] Nenhum `Date`/`Calendar`; dinheiro em `BigDecimal`
- [ ] Recursos fechados com try-with-resources; nenhuma exceção engolida
- [ ] Concorrência via executors/virtual threads, sem `Thread` manual
