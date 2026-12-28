# Dados Pessoais · Senac

API de cadastro de pessoas feita nas aulas de Desenvolvimento de Sistemas Web, com **Java 17, Spring Boot, Spring Data JPA, H2 e Spring Security com JWT**.

## O que tem aqui

- Cadastro, consulta, busca, alteração e exclusão de pessoas em `/pessoas`.
- Login em `/login`, que devolve um token JWT.
- Permissões por papel: `ADMIN`, `GERENTE` e `USER`. Só `ADMIN` cadastra, altera ou exclui pessoas.
- Validação dos dados, incluindo a confirmação de senha.
- Documentação da API com springdoc-openapi.

## Como rodar

Com JDK 17 ou mais recente e Maven instalados:

```sh
mvn spring-boot:run -Dproject.build.sourceEncoding=ISO-8859-1
```

O parâmetro de codificação é necessário porque o `application.properties` tem acentos fora do padrão UTF-8.

Abra <http://localhost:8080/index.html>. A documentação da API fica em <http://localhost:8080/swagger-ui.html>. O banco H2 fica em memória e recebe pessoas e usuários fictícios ao iniciar ([DataInitializer.java](src/main/java/br/senac/tads/dsw/dados_pessoais/configuracao/DataInitializer.java)).

A chave JWT do `application.properties` serve só para estudo. Para usar outra, defina a variável de ambiente `JWT_SECRET`.
