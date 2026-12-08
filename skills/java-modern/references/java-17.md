# Java 17 (LTS, set/2021) — baseline

Recursos finais disponíveis (acumulados de 11 a 17). Todos também valem em 21 e 25.

## Records (JEP 395, Java 16)

```java
public record Money(BigDecimal amount, Currency currency) {
    public Money {                                   // construtor compacto: valida e normaliza
        Objects.requireNonNull(amount, "amount");
        Objects.requireNonNull(currency, "currency");
        amount = amount.setScale(currency.getDefaultFractionDigits(), RoundingMode.HALF_EVEN);
    }
    public Money plus(Money other) {
        requireSameCurrency(other);
        return new Money(amount.add(other.amount), currency);
    }
}
```
- Use para DTOs, value objects, eventos, chaves compostas, resultados de método.
- Coleções em record: faça `items = List.copyOf(items)` no construtor compacto (record é raso).
- **Não** use record como entidade JPA (precisa de mutabilidade e construtor sem args). Pode usar como `@Embeddable` (Hibernate 6.2+) e projeção.
- Records locais dentro de métodos para resultados intermediários.

## Sealed classes (JEP 409, Java 17)

```java
public sealed interface PaymentResult permits Approved, Declined, Pending {}
public record Approved(String authCode) implements PaymentResult {}
public record Declined(String reason) implements PaymentResult {}
public record Pending(Instant retryAt) implements PaymentResult {}
```
- Modela "um de N" de forma fechada — alternativa tipada a enums com dados ou a exceções para fluxo.
- Em 17 consuma com `instanceof` pattern; a exaustividade no `switch` chega no 21.

## Pattern matching para `instanceof` (JEP 394, Java 16)

```java
if (result instanceof Declined d && d.reason().startsWith("FRAUD")) { ... }
```
Elimine casts manuais. Em `equals`: `return o instanceof Money m && amount.equals(m.amount) && ...`.

## Switch expressions (JEP 361, Java 14)

```java
int days = switch (month) {
    case FEBRUARY -> 28;
    case APRIL, JUNE, SEPTEMBER, NOVEMBER -> 30;
    default -> 31;
};
```
- Use a forma `->` (sem fall-through). Em switch sobre `enum` sem `default`, o compilador exige exaustividade em expressões — **omita o `default`** para ganhar erro de compilação quando um valor novo surgir.
- `yield` para blocos.
- Pattern matching **em switch** é preview no 17 — não use.

## Text blocks (JEP 378, Java 15)

```java
String sql = """
    SELECT o.id, o.total
      FROM orders o
     WHERE o.customer_id = ?
    """;
```
Use `formatted(...)` para interpolar valores **não controlados pelo usuário**; para SQL sempre parâmetros bind.

## Outros úteis
- Helpful NullPointerExceptions (14): mensagem indica qual variável era null — mantenha habilitado.
- `Stream.toList()` (16), `Stream.mapMulti` (16).
- `String`: `isBlank`, `strip`, `lines`, `repeat` (11); `indent`, `transform` (12).
- `Collectors.teeing` (12); `Files.readString`/`writeString` (11); `HttpClient` (11) — com timeout sempre.
- `RandomGenerator` (17): `RandomGenerator.of("L64X128MixRandom")`.
- `var` em lambdas (11) para anotar parâmetros.

## Mudanças de plataforma importantes
- **Encapsulamento forte dos internos do JDK** (JEP 403): `--illegal-access` não existe mais; libs que usam reflexão em `sun.*`/internos falham. Atualize dependências antigas (Lombok, mapeadores, mocks).
- Security Manager deprecated for removal (JEP 411).
- Applet API, RMI Activation, compiladores AOT/JIT experimentais removidos.
