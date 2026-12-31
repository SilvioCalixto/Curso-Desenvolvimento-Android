# Curso-Desenvolvimento-Android — AppListaCurso (2023)

Projeto de estudo de novembro de 2023: um aplicativo Android em Java chamado `AppListaCurso`, ideia de uma lista de interessados em um curso. Deixo explícito: Android e Java **não são a minha stack atual** — foi um estudo pontual da época, não trabalho com desenvolvimento Android nem com Java como stack principal (e Java não é JavaScript).

## O que tem aqui

- `AppListaCurso/` — projeto Android Studio com Gradle (build em Kotlin DSL, Android Gradle Plugin 8.1.3), `compileSdk`/`targetSdk` 33 e `minSdk` 28.
- Dependências: AppCompat, Material e ConstraintLayout.
- Código organizado em camadas `model`/`view`/`controller` dentro de `app/src/main/java/devandroid/silvio/applistacurso/`, mas o app ficou no começo: a tela (`activity_main.xml`) tem os campos de nome, sobrenome, curso desejado e telefone, a `MainActivity` apenas atribui valores fixos a um objeto `Pessoa`, e as classes `Curso` e `CursoController` estão vazias. Não há salvamento nem lista funcionando.

## Como abrir

Abra a pasta `AppListaCurso/` no Android Studio e rode em um emulador ou aparelho. Como é um projeto de 2023, o Gradle e as dependências podem pedir atualização antes de compilar nas ferramentas atuais.
