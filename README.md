# Estudo Dart 3.13 e 3.14

Projeto de estudos sobre as novidades do **Dart 3.13** e do **Dart 3.14**, voltado a quem está começando com Dart e Flutter. Serve de ambiente para praticar os exemplos, com comparações "antes e depois", exercícios e desafios.

## Conteúdo estudado

| Versão | Assuntos |
|---|---|
| Dart 3.13 | Primary constructors, sintaxe curta de construtores, mudança de `final`/`var` em parâmetros comuns, `Future.pause`, melhorias do `dart format` |
| Dart 3.14 | `dart migrate`, `rangeEquals` em typed data, FFIgen/JNIgen, WebAssembly, migração da interoperabilidade JS legada |

## Como estudar

1. Leia a visão geral de cada versão.
2. Digite os exemplos neste projeto, em vez de só ler.
3. Resolva os exercícios antes de consultar o gabarito.
4. Rode `dart format .` e `dart analyze` para validar o código.
5. Termine com um mini projeto que use o que aprendeu.

## Requisitos

- **Dart SDK 3.14.0 ou superior.**
- Se você usa Flutter, ele traz uma versão específica do Dart. Confira com `flutter --version` e não instale um Dart separado para "forçar" uma versão mais nova.

## Como executar

Instale as dependências:

```bash
dart pub get
```

Execute um arquivo Dart:

```bash
dart run caminho/do/arquivo.dart
```

## Qualidade do código

```bash
dart format .    # formata o código
dart analyze     # análise estática
dart test        # executa os testes
```

## Referências

- [Anúncio do Dart 3.13](https://dart.dev/blog/announcing-dart-3-13)
- [Anúncio do Dart 3.14](https://dart.dev/blog/announcing-dart-3-14)
- [Changelog do Dart SDK](https://dart.dev/changelog)
- [Evolução da linguagem](https://dart.dev/resources/language/evolution)
