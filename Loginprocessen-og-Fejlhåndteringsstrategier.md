I denne dokumentation beskrives loginprocessen og fejlhåndteringsstrategier i Ønskeliste Applikationen med den nyeste sikkerhedskonfiguration.

## Loginprocessen

Applikationen gør brug af Spring Security til at administrere login, autorisation, og fejlhåndtering. Her er de vigtigste elementer i processen:

### 1. Sikkerhedskonfiguration (SecurityConfig)
`SecurityConfig`-klassen indeholder den centrale opsætning for login og sikkerhed i applikationen:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final CustomUserDetailsService customUserDetailsService;
    private final PasswordEncoder passwordEncoder;

    public SecurityConfig(CustomUserDetailsService customUserDetailsService, PasswordEncoder passwordEncoder) {
        this.customUserDetailsService = customUserDetailsService;
        this.passwordEncoder = passwordEncoder;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .csrf(csrf -> csrf.disable())  // Deaktiver CSRF til udvikling, aktiver for produktion
                .authorizeHttpRequests(authorize -> authorize
                        .requestMatchers("/css/**", "/register", "/login").permitAll()
                        .anyRequest().authenticated()
                )
                .formLogin(form -> form
                        .loginPage("/login")
                        .defaultSuccessUrl("/profile") // TODO: Justeres til den ønskede side for brugere efter login
                        .permitAll()
                )
                .logout(logout -> logout
                        .logoutUrl("/logout")
                        .logoutSuccessUrl("/login?logout")
                        .permitAll()
                );

        return http.build();
    }
}
```

**Konfigurationsdetaljer**:
- **CSRF Beskyttelse**: CSRF (Cross-Site Request Forgery) er deaktiveret til udvikling. Sørg for at aktivere det i produktionsmiljøet.
- **Autorisation**: Tilgængelighed er angivet med:
  - **`/css/**`, `/register`, `/login`**: Tilgængelig uden login.
  - **Andre sider**: Kræver, at brugeren er logget ind.
- **Form Login**: Angiver login-siden (`/login`), hvor brugeren vil blive omdirigeret ved fejlslagent login eller logout. Efter succesfuld login bliver brugeren dirigeret til `/profile`.
- **Logout**: Brugeren kan logge ud via `/logout`, og omdirigeres herefter til `/login?logout`, hvor en logout-besked vises.

### 2. Login-side (View)
Login-siden (`login.html`) er en simpel Thymeleaf-skabelon med inputfelter til email og adgangskode. Formdata sendes til `/login`, hvor det valideres af Spring Security.

**HTML-struktur**:
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Login</title>
    <link rel="stylesheet" th:href="@{/css/style.css}" />
</head>
<body class="bg-gray-100">
<div class="container shadow bg-white rounded mt-4 p-4">
    <h2 class="text-center text-lg text-blue-500 mb-4">Login</h2>
    <form th:action="@{/login}" method="post">
        <div>
            <label>Email:</label>
            <input type="email" name="username" required />
        </div>
        <div>
            <label>Password:</label>
            <input type="password" name="password" required />
        </div>
        <button type="submit" class="bg-blue-500 text-white p-2 rounded">Login</button>
    </form>
    <div th:if="${param.error}" class="text-red-500 text-center mt-4">Ugyldig email eller adgangskode</div>
    <div th:if="${param.logout}" class="text-green-500 text-center mt-4">Du er logget ud</div>
</div>
</body>
</html>
```

### 3. Fejlhåndtering under Login

**Ugyldig Email eller Adgangskode**: Hvis brugeren indtaster forkert email eller adgangskode, bliver de omdirigeret til `/login?error=true`, og en fejlmeddelelse vises:
```html
<div th:if="${param.error}" class="text-red-500 text-center mt-4">Ugyldig email eller adgangskode</div>
```

**Logout Feedback**: Ved logout omdirigeres brugeren til `/login?logout=true`, og en besked vises, som bekræfter logout:
```html
<div th:if="${param.logout}" class="text-green-500 text-center mt-4">Du er logget ud</div>
```

## Opsummering

Denne sikkerhedskonfiguration sikrer, at:
- Kun autoriserede brugere får adgang til beskyttede områder.
- Brugeren bliver tydeligt informeret, hvis login fejler.
- Applikationen tilbyder en intuitiv og sikker login- og logout-proces for brugeren.