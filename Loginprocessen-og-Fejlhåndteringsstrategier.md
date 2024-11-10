# Loginprocessen og Fejlhåndteringsstrategier

I denne del af dokumentationen beskrives loginprocessen i Ønskeliste Applikationen samt de anvendte fejlhåndteringsstrategier.

## Loginprocessen

Loginprocessen i applikationen gør det muligt for registrerede brugere at logge ind med deres email og adgangskode. Her er de vigtigste elementer og trin i processen:

### 1. Login-side (View)
Login-siden (`login.html`) er bygget med Thymeleaf og indeholder et simpelt formularlayout med inputfelter til email og adgangskode. Layoutet er responsivt og har en stil, der forbedrer brugeroplevelsen.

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

**Beskrivelse**:
- Formularen poster data til `/login`, hvor autentificeringsprocessen håndteres af Spring Security.
- Hvis brugeren indtaster ugyldige oplysninger, vises en fejlmeddelelse.
- Ved succesfuld logout vises en bekræftelsesmeddelelse.

### 2. Spring Security Konfiguration
Spring Security håndterer autentificeringsprocessen og beskytter endpoints. Konfigurationen specificerer, hvordan applikationen skal behandle loginanmodninger.

```java
@Override
protected void configure(HttpSecurity http) throws Exception {
    http
        .authorizeRequests()
            .antMatchers("/register", "/login", "/css/**").permitAll()
            .anyRequest().authenticated()
        .and()
        .formLogin()
            .loginPage("/login")
            .defaultSuccessUrl("/wishlists", true)
            .failureUrl("/login?error=true")
        .and()
        .logout()
            .logoutUrl("/logout")
            .logoutSuccessUrl("/login?logout=true");
}
```

**Konfigurationsdetaljer**:
- **Autorisation**: Uautoriserede brugere har adgang til registrerings- og login-siderne, mens alle andre sider kræver login.
- **Form Login**: Indstiller login-siden, standard-succes-URL (`/wishlists`), og fejlside ved fejl (`/login?error=true`).
- **Logout**: Logger brugeren ud og omdirigerer til login-siden med en logout-bekræftelse (`/login?logout=true`).

### 3. Fejlhåndtering under Login

Applikationen anvender flere fejlhåndteringsstrategier til loginprocessen for at sikre god brugeroplevelse og feedback til brugeren.

- **Ugyldig Email eller Adgangskode**: Hvis en bruger indtaster forkerte loginoplysninger, bliver de omdirigeret til `/login?error=true`, hvor en fejlmeddelelse vises med Thymeleaf:
  ```html
  <div th:if="${param.error}" class="text-red-500 text-center mt-4">Ugyldig email eller adgangskode</div>
  ```

- **Logout Feedback**: Når brugeren logger ud, omdirigeres de til `/login?logout=true`, og en besked vises, der bekræfter, at logout var succesfuldt:
  ```html
  <div th:if="${param.logout}" class="text-green-500 text-center mt-4">Du er logget ud</div>
  ```

### 4. Sikkerhedskrav og Validering

Spring Security sikrer, at kun autentificerede brugere har adgang til beskyttede endpoints. Systemet kræver email- og adgangskodekombinationen ved login og benytter Spring Security’s indbyggede autentificeringsmekanismer. Desuden er følgende sikkerhedskrav implementeret:

- **Brugerunikt Email og Brugernavn**: Gennem valideringsannoteringerne `@UniqueEmail` og `@UniqueUsername`, sikrer applikationen, at hver bruger har en unik email og brugernavn.

## Opsummering

Loginprocessen og de tilhørende fejlhåndteringsstrategier sikrer, at:
- Brugerne nemt kan logge ind med deres email og adgangskode.
- Applikationen viser relevante fejlmeddelelser og logout-beskeder.
- Spring Security beskytter applikationen mod uautoriseret adgang til beskyttede sider.