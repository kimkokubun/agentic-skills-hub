---
name: spring-boot-security
description: Use ao configurar ou revisar segurança em Spring Boot — Spring Security (SecurityFilterChain, lambda DSL), OAuth2 Resource Server com JWT, autorização por método, CORS/CSRF, gestão de segredos, headers, proteção do Actuator, validação de entrada e dependências vulneráveis (OWASP).
---

# Segurança em Spring Boot

## Princípios

- **Negar por padrão**: toda rota exige autenticação, exceto as explicitamente liberadas.
- **Não implemente autenticação própria.** Use um IdP (Keycloak, Okta, Entra ID, Cognito) e a aplicação como OAuth2 Resource Server validando JWT. Spring Authorization Server se precisar ser o IdP.
- Segurança é testada como funcionalidade (ver `spring-boot-testing`).

## SecurityFilterChain (Spring Security 6.x/7.x — lambda DSL)

```java
@Configuration
@EnableMethodSecurity
class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http
            .securityMatcher("/api/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(HttpMethod.GET, "/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()))
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable())   // OK apenas para API stateless com bearer token
            .build();
    }
}
```

```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://idp.acme.com/realms/shop
spring.security.oauth2.resourceserver.jwt.audiences=shop-api
```

- Valide **issuer e audience**. Mapeie roles/claims com um `JwtAuthenticationConverter` explícito.
- CSRF desabilitado **somente** em APIs stateless com bearer token. Apps com sessão/cookie mantêm CSRF.
- Não use `WebSecurityConfigurerAdapter` nem `antMatchers` (removidos).

## Autorização

- Regras grossas no filter chain; regras de domínio com `@PreAuthorize` no serviço:
  `@PreAuthorize("hasAuthority('SCOPE_orders:write')")`.
- **Autorização por objeto** (o usuário pode ver *este* pedido?) é a falha nº 1 do OWASP API Top 10 (BOLA). Sempre filtre por dono/tenant na consulta, não só no controller.
- Multitenancy: tenant vem do token, nunca de parâmetro do cliente.

## CORS

- Configure origens explícitas via `CorsConfigurationSource`; nunca `allowedOrigins("*")` com credenciais.

## Segredos

- Nada de segredo em `application.yml`, código ou imagem. Use Vault (Spring Cloud Vault), AWS Secrets Manager/Parameter Store, Azure Key Vault, GCP Secret Manager ou Secrets do Kubernetes montados como arquivo (`spring.config.import=configtree:/etc/secrets/`).
- Rotacione credenciais; prefira credenciais dinâmicas/identidade de workload (IRSA, Workload Identity) a senhas estáticas.

## Actuator

- Exponha via web só `health`, `info`, `prometheus`:
  `management.endpoints.web.exposure.include=health,info,prometheus`
- Actuator em porta separada (`management.server.port=8081`) não exposta publicamente.
- `management.endpoint.health.show-details=when-authorized`. Nunca exponha `env`, `heapdump`, `configprops` sem autenticação — vazam segredos.

## Entrada e saída

- Bean Validation em todo input; limite tamanho de payload e de upload.
- Somente queries parametrizadas (JPA/JdbcClient). Nunca concatene SQL/JPQL.
- Respostas de erro sem detalhes internos (ProblemDetail genérico em 500).
- Logs sem dados pessoais/tokens; mascare PII (LGPD/GDPR).

## Headers e transporte

- TLS terminado no ingress/gateway; `server.forward-headers-strategy=framework` atrás de proxy.
- Spring Security já envia `X-Content-Type-Options`, `X-Frame-Options`, HSTS (em HTTPS); adicione CSP em apps que servem HTML.
- Rate limiting no API gateway (ou Bucket4j) para endpoints sensíveis (login, OTP).

## Cadeia de suprimentos

- Dependabot/Renovate + OWASP Dependency-Check ou Snyk/Trivy no CI; falhe build em CVE crítica.
- Gere SBOM (CycloneDX plugin) e escaneie a imagem.
- Mantenha Spring Boot em versão suportada (consulte a política de suporte em spring.io).

## Checklist

- [ ] `anyRequest().authenticated()` no final de toda chain
- [ ] JWT com issuer + audience validados
- [ ] Checagem de propriedade/tenant em toda consulta por ID
- [ ] Nenhum segredo no repositório; Actuator restrito
- [ ] Scan de dependências e imagem no CI
