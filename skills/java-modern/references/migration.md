# Migração entre LTS: 17 → 21 → 25

Pode-se ir direto de 17 para 25; os passos abaixo listam o que verificar em cada salto.

## Processo
1. Atualize ferramentas primeiro: Maven ≥ 3.9 / Gradle com suporte à versão alvo, compiler/surefire plugins, Lombok, Mockito, ByteBuddy, Jacoco, Error Prone, ASM/cglib transitivos.
2. Rode `jdeps --jdk-internals` e `jdeprscan --release N` no artefato.
3. Rode as receitas OpenRewrite: `org.openrewrite.java.migrate.UpgradeToJava21` / `UpgradeToJava25`.
4. Compile com `--release N`; trate warnings novos.
5. Testes completos + teste de carga comparando GC, latência e memória com a versão anterior.
6. Atualize imagem base do container e o toolchain do CI juntos.
7. Só depois, adote recursos novos de linguagem (refactors separados da troca de versão).

## 17 → 21
- [ ] Charset padrão agora é UTF-8: revise I/O sem charset explícito (arquivos, `FileReader`, `String.getBytes()`), especialmente em Windows.
- [ ] Mockito/ByteBuddy como `-javaagent` nos testes (warning de dynamic agent loading).
- [ ] Remova usos de `finalize`, `Thread.stop`, `new Locale(...)`, `new URL(String)`.
- [ ] Se adotar virtual threads: procure `synchronized` envolvendo I/O e pools que limitavam concorrência implicitamente.
- [ ] Spring Boot ≥ 3.2 para virtual threads; Hibernate/Jackson atualizados.

## 21 → 25
- [ ] Remova dependência do Security Manager.
- [ ] Libs nativas (JNI) e usuários de `sun.misc.Unsafe` (Netty, caches off-heap, serializadores): atualize e adicione `--enable-native-access=ALL-UNNAMED` onde necessário.
- [ ] Remova flags de ZGC não generational (`-XX:-ZGenerational`).
- [ ] Reavalie contornos de pinning (`ReentrantLock` no lugar de `synchronized`) — não são mais necessários, mas também não fazem mal.
- [ ] Avalie AOT cache e compact object headers em ambiente de teste de carga.
- [ ] Spring Boot 3.5+/4.x e frameworks com suporte oficial a 25.

## Modernização sugerida após o upgrade (incremental)
1. DTOs/value objects → `record`.
2. Hierarquias com `instanceof` em cascata → `sealed` + `switch` com patterns.
3. `list.get(0)` / `get(size-1)` → `getFirst()` / `getLast()`.
4. `collect(Collectors.toList())` → `toList()` (cuidado: imutável).
5. `ThreadLocal` de contexto → `ScopedValue` (25).
6. Variáveis ignoradas → `_` (22+).
