## Registreringsprocessen og Fejlhåndtering i Thymeleaf

### Registreringsprocessen

#### 1. Registreringsformular
Brugeren kan oprette en konto via en formular, der binder data til `AppUser`-modellen. Formularen inkluderer følgende felter:
   - **Email**: Valideres som en gyldig email, og skal være unik. Valideringen håndteres af `@UniqueEmail`.
   - **Adgangskode**: Skal have en minimumslængde på 8 tegn.
   - **Brugernavn**: Skal være unikt og have mindst 3 tegn, valideres med `@UniqueUsername`.

Thymeleaf anvendes til at binde felterne til `AppUser`-modellen vha. `th:field`, hvilket gør visningen intuitiv for brugeren.

#### 2. Validering i `AppUser` Modellen
`AppUser`-modellen indeholder feltvalideringer og brugerdefinerede annoteringer:

   - **@UniqueEmail**: Sikrer, at emailen er unik. Dette opnås med `UniqueEmailValidator`, som checker om emailen allerede findes i databasen.
   - **@UniqueUsername**: Sikrer, at brugernavnet er unikt via `UniqueUsernameValidator`.

**Eksempel på validering i `AppUser`:**
```java
@NotBlank
@Email
@UniqueEmail
@Column(unique = true)
private String email;
```

#### 3. `AppUserService` Metoder
`AppUserService` håndterer oprettelse og lagring af brugere i databasen:

   - **`saveUser` Metoden**:
     - Krypterer brugerens adgangskode før lagring.
     - Gemmer brugeren i databasen med `AppUserRepository`.
     - **Eksempel**:
       ```java
       public AppUser saveUser(AppUser appUser) {
           appUser.setPassword(passwordEncoder.encode(appUser.getPassword()));
           return appUserRepository.save(appUser);
       }
       ```

#### 4. Fejlhåndtering i Thymeleaf-formularen
Thymeleaf-formularen viser fejlbeskeder, hvis valideringen fejler:
   - **Email, Brugernavn og Adgangskode**: Hvert felt har en `th:errors`-sektion, som viser relevante fejlbeskeder direkte ved inputfelterne.
   - **Eksempel på Thymeleaf-kode**:
     ```html
     <div th:if="${#fields.hasErrors('email')}" th:errors="*{email}" class="error-message"></div>
     ```

#### 5. Controller og Endpoint
Data fra registreringsformularen sendes til `POST /register`-endpointet i `UserController`. Controlleren håndterer valideringsfejl og videresender dataen til Thymeleaf, hvis nødvendigt:
   - **BindingResult**: Bruges til at håndtere eventuelle valideringsfejl, som vises i Thymeleaf-formularen.
   - **Succes-omdirigering**: Ved succesfuld registrering omdirigeres brugeren til `/login` med en succesmeddelelse.
   - **Fejl-omdirigering**: Ved valideringsfejl forbliver brugeren på registreringssiden, og fejlmeddelelserne vises.

### Fejlhåndtering i Thymeleaf

#### 1. Feltvalidering
Thymeleaf-skabeloner understøtter inline valideringsbeskeder, som vises ved siden af felterne i registreringsformularen. 

#### 2. Brugerdefinerede Valideringsannoteringer
Brugerdefinerede valideringsannoteringer som `@UniqueEmail` og `@UniqueUsername` sikrer, at email og brugernavn er unikke. 
   - **`UniqueEmailValidator` og `UniqueUsernameValidator`** anvender `AppUserRepository` til at verificere, at der ikke findes en bruger med samme email eller brugernavn.

#### 3. Global Fejlhåndtering
Globale fejl kan håndteres med `@ControllerAdvice`, hvilket giver en ensartet fejlhåndtering på tværs af applikationen.

#### 4. Brugerdefinerede Fejlsider
I tilfælde af alvorlige fejl har applikationen brugerdefinerede fejlsider (f.eks. `error/404.html` og `error/500.html`), der giver brugeren nyttige meddelelser og vejledning til næste trin.