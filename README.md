# Kiwi

Kiwi is a Java library for working with asynchronous events and changing application state. A `Publisher<T>` produces values. Its `Observable<T>` lets callers transform and subscribe to those values without exposing the publisher.

## Installation

Use **Java 26 or later**. Add the dependency from [Maven Central](https://repo.maven.apache.org/maven2/com/github/tix320/kiwi/3.0.0/) with either Gradle or Maven.

**Gradle** (Groovy DSL)

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.github.tix320:kiwi:3.0.0'
}
```

**Maven**

```xml
<dependency>
    <groupId>com.github.tix320</groupId>
    <artifactId>kiwi</artifactId>
    <version>3.0.0</version>
</dependency>
```

## Transform a stream

Save this as `src/main/java/example/KiwiDemo.java` and run `example.KiwiDemo`. It doubles each number, keeps results above 10 and prints `[16, 24]`.

```java
package example;

import com.github.tix320.kiwi.observable.Observable;
import java.time.Duration;

public class KiwiDemo {
    public static void main(String[] args) {
        var results = Observable.of(4, 8, 12)
                .map(value -> value * 2)
                .filter(value -> value > 10)
                .toList()
                .get(Duration.ofSeconds(5));

        System.out.println(results);
    }
}
```

`Observable.of(...)` creates a finite source. `toList()` emits a single list when the source completes. For a live stream, subscribe to individual items or use `take(n)` to limit the number of items you collect.

## Choose a publisher

Use `publisher.asObservable()` to expose the read side of a publisher.

| Factory | What a new subscriber receives |
| --- | --- |
| `Publisher.simple()` | New items published after it subscribes. |
| `Publisher.single(initialValue)` | The current value, followed by updates. Use `single()` to start without a value. |
| `Publisher.mono()` | One value, even if it was published before subscription. Publishing that value completes the publisher. |
| `Publisher.buffered(size)` | Up to `size` recent items, then new items. Use `buffered()` only when you can retain the full history. |

Publish non-null values with `publish(item)`. Use `complete()` for normal completion or `abort(error)` to signal a source failure. A closed publisher rejects further publications.

## Subscribe and control demand

For simple consumption, use `observable.subscribe(System.out::println)`. To handle lifecycle callbacks, extend `FlexibleSubscriber<T>`, which requests unbounded demand by default.

For manual demand, extend `Subscriber<T>`. In `DemandDemo.java`, the subscriber requests one item at a time and prints `1`, `2` and `3` on separate lines. The main thread waits for completion because delivery is asynchronous.

```java
package example;

import com.github.tix320.kiwi.observable.Completion;
import com.github.tix320.kiwi.observable.Subscriber;
import com.github.tix320.kiwi.observable.Subscription;
import com.github.tix320.kiwi.publisher.Publisher;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.TimeUnit;

public class DemandDemo {
    public static void main(String[] args) throws Exception {
        var source = Publisher.<Integer>simple();
        var done = new CompletableFuture<Void>();

        source.asObservable().subscribe(new Subscriber<Integer>() {
            @Override
            protected void onSubscribe(Subscription subscription) {
                subscription.request(1);
            }

            @Override
            protected void onNext(Integer item) {
                System.out.println(item);
                subscription().request(1);
            }

            @Override
            protected void onError(Throwable error) {
                done.completeExceptionally(error);
            }

            @Override
            protected void onComplete(Completion completion) {
                done.complete(null);
            }
        });

        source.publish(1);
        source.publish(2);
        source.publish(3);
        source.complete();
        done.get(5, TimeUnit.SECONDS);
    }
}
```

- `onSubscribe` runs synchronously before `subscribe` returns. Each subscriber instance accepts one subscription.
- Call `subscription().cancel()` to stop receiving items. A callback already in progress may finish.
- An explicit source failure ends the stream through `onError`. The scheduler reports exceptions from callbacks and operator functions separately, and later signals can still arrive.

See the [behavioral contracts](MANIFEST.md) for ordering, demand, cancellation and failure handling.

## Operators and waiting

| Goal | API |
| --- | --- |
| Transform or inspect values | `map`, `filter`, `peek` |
| Select part of a stream | `skip`, `take`, `takeWhile`, `takeUntil` |
| Take only the first item | `toMono()` |
| Collect a completed stream | `toList`, `toMap`, `join` |
| Forward values from multiple sources | `Observable.merge(first, second)` |
| Pair successive values from two sources | `Observable.zip(first, second)` |
| Combine the latest values whenever either source changes, once both have emitted | `Observable.combineLatest(first, second)` |

Use `get(Duration)` to wait for one value or `await(Duration)` to wait for completion. Both block the calling thread. The no-argument variants are deprecated.

## Observable properties

A property exposes its current value with `getValue()` and a stream of changes with `asObservable()`. This example, `PropertyDemo.java`, updates two properties and prints `Grace Hopper`.

```java
package example;

import com.github.tix320.kiwi.property.Property;

public class PropertyDemo {
    public static void main(String[] args) {
        var first = Property.forObject("Ada");
        var last = Property.forObject("Lovelace");

        Property.updateAtomic(first, last, () -> {
            first.setValue("Grace");
            last.setValue("Hopper");
        });

        System.out.println(first.getValue() + " " + last.getValue());
    }
}
```

`Property.updateAtomic(...)` batches notifications until the properties are unfrozen. If the action fails, changes already made remain in place. Other factories include `forState`, `forList`, `forSet`, `forMap` and `forBiMap`.

## Java modules and scheduling

For JPMS applications, put this descriptor in `src/main/java/module-info.java`.

```java
module demo.kiwi {
    requires com.github.tix.kiwi;
}
```

Kiwi supplies a default scheduler. Applications that need to control execution can provide a `Scheduler` with `KiwiSchedulerHolder.changeTo(scheduler)`. Both types are in `com.github.tix320.kiwi.observable.scheduler`.

## Versioning

This project follows [Semantic Versioning](https://semver.org/).

## License

Kiwi is released under the [Apache License, Version 2.0](LICENSE).

## Author

Created by [tix320](https://github.com/tix320)
