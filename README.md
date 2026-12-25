# Benchmark

Accurate microbenchmarks for Dart with jackknife confidence intervals.

## Usage

```dart
import 'package:benchmark/benchmark.dart';

void main() {
  experiments(
    title: 'List performance',
    experiments: {
      'List.add': () {
        final list = [];
        for (var i = 0; i < 1000; i++) list.add(i);
      },
      'List.addAll': () {
        final list = [];
        list.addAll(List.generate(1000, (i) => i));
      },
    },
  );
}
```

Run individual benchmark scripts from `bin/` with `dart run bin/<script>.dart`.

## License

The MIT License, see [LICENSE](LICENSE).
