# Value types

An option's or positional argument's value arrives as text. A *value
type* turns that text into a typed value, or says what it expected
instead, for the error message. Argmas has `ints`, `ints64`, `floats`,
`strings`, `paths`, `directories`, and `choices([...])`; any other
type implements `ValueType`.

Argmas's errors share one root. A value type throws `InvalidValue` for
text that means no value: the text given, and briefly why (`not an
integer`, `out of range`, `not a number`, `not finite`, `not one of the
choices`). A program's own value types throw it too.

    export sealed interface ArgmasError extends Error {}
    export class InvalidValue(public text: String, public reason: String) extends ArgmasError {}

    export interface ValueType<T> {

What a valid value looks like, in English, finishing "expected …" in
an error, as in "invalid value 'abc' for --level: expected an
integer".

      public get expected(): String;

The same in the command's [messages](messages.temper.md), which may
be translated. By default, `expected` as it is; Argmas's own types
use their messages, and a program's types can too.

      public expectedIn(messages: MessageTable): String { expected }

The value the text means, or `InvalidValue` when it means none.

      public parse(text: String): T throws InvalidValue;

The text for a value, for defaults in help, so that parsing it gives
the value back.

      public format(value: T): String;

The values allowed, when there's a fixed list, for help and
suggestions; empty when any value that parses is allowed.

      public get choices(): List<String> { [] }

How a shell [completes](complete.temper.md) a value that starts with
`partial`: by default, the choices that start with it, if there's a
list, and nothing otherwise. A type can offer values found when the
program runs, or ask the shell to complete files or directories.

      public complete(partial: String): Completion {
        new Completion(choicesStarting(choices, partial), Directive.none, "")
      }
    }

The choices that start with `partial`, as candidates.

    let choicesStarting(choiceList: List<String>, partial: String): List<Candidate> {
      let out = new ListBuilder<Candidate>();
      for (let c of choiceList) {
        if (startsWith(c, partial)) { out.add(new Candidate(c, "")); }
      }
      out.toList()
    }

## Integers

`ints` takes decimal integers that fit in 32 bits: an optional `+` or
`-`, then ASCII digits, with leading zeros allowed (`007` is 7). No
spaces, underscores, or other bases, so `1_000`, `0x10`, and ` 5` are
errors, the same in every language.

    export let ints: ValueType<Int> = new IntType();

    class IntType extends ValueType<Int> {
      public get expected(): String { expectedIn(new MessageTable()) }
      public expectedIn(messages: MessageTable): String { messages.text("expected.integer") }

      public parse(text: String): Int throws InvalidValue {
        integerText(text, "2147483647", "2147483648").toInt32() orelse throw new InvalidValue(text, "out of range")
      }

      public format(value: Int): String { value.toString() }
    }

`ints64` takes the same text for integers that fit in 64 bits, from
-9223372036854775808 to 9223372036854775807, as `Int64` values, for
sizes, timestamps, and other numbers past 32 bits.

    export let ints64: ValueType<Int64> = new Int64Type();

    class Int64Type extends ValueType<Int64> {
      public get expected(): String { expectedIn(new MessageTable()) }
      public expectedIn(messages: MessageTable): String { messages.text("expected.integer") }

      public parse(text: String): Int64 throws InvalidValue {
        integerText(text, "9223372036854775807", "9223372036854775808").toInt64() orelse throw new InvalidValue(text, "out of range")
      }

      public format(value: Int64): String { value.toString() }
    }

Both check the text and its range here, rather than leaving the range
to each language's conversion, so every language agrees on the edges.
`integerText` gives the integer in JSON's syntax (no `+`, no leading
zeros), which `toInt32` and `toInt64` read the same everywhere, when
its magnitude is at most `most` (or `mostNegative` with a `-`), and
throws `InvalidValue` otherwise.

    let integerText(text: String, most: String, mostNegative: String): String throws InvalidValue {
      let digits = new StringBuilder();
      var negative = false;
      var seenDigit = false;
      var significant = false;
      for (var i = String.begin; text.hasIndex(i); i = text.next(i)) {
        let c = text[i];
        if (i == String.begin && (c == char'-' || c == char'+')) {
          negative = c == char'-';
        } else if (isDigit(c)) {
          seenDigit = true;
          if (c != char'0' || significant) {
            significant = true;
            digits.appendCodePoint(c) orelse panic();
          }
        } else {
          throw new InvalidValue(text, "not an integer");
        }
      }
      if (!seenDigit) { throw new InvalidValue(text, "not an integer") }
      let magnitude = digits.toString();
      if (magnitude.isEmpty) { return "0"; }
      if (!atMost(magnitude, if (negative) { mostNegative } else { most })) {
        throw new InvalidValue(text, "out of range")
      }
      if (negative) { "-${magnitude}" } else { magnitude }
    }

Whether one magnitude, in digits without leading zeros, is at most
another: fewer digits, or as many and none greater at the first that
differs.

    let atMost(digits: String, limit: String): Boolean {
      let length = codePointCount(digits);
      let limitLength = codePointCount(limit);
      if (length != limitLength) { return length < limitLength; }
      var i = String.begin;
      var j = String.begin;
      while (digits.hasIndex(i)) {
        if (digits[i] != limit[j]) { return digits[i] < limit[j]; }
        i = digits.next(i);
        j = limit.next(j);
      }
      true
    }

## Floats

`floats` takes decimal numbers: an optional sign, digits with an
optional fraction (`1`, `1.5`, `.5`, `5.`), and an optional exponent
(`1e3`, `2.5E-4`). Only finite values are allowed, so `inf`, `NaN`,
and `1e999` are errors.

    export let floats: ValueType<Float64> = new FloatType();

    class FloatType extends ValueType<Float64> {
      public get expected(): String { expectedIn(new MessageTable()) }
      public expectedIn(messages: MessageTable): String { messages.text("expected.number") }

      public parse(text: String): Float64 throws InvalidValue {

The text is checked here and rewritten in JSON's number syntax, which
`toFloat64` reads the same way everywhere: no `+`, no leading zeros,
and digits on both sides of a point.

        let json = new StringBuilder();
        var i = String.begin;
        if (text.hasIndex(i) && (text[i] == char'-' || text[i] == char'+')) {
          if (text[i] == char'-') { json.append("-"); }
          i = text.next(i);
        }
        let whole = new StringBuilder();
        var wholeDigits = false;
        while (text.hasIndex(i) && isDigit(text[i])) {
          wholeDigits = true;
          if (text[i] != char'0' || whole.toString() != "") {
            whole.appendCodePoint(text[i]) orelse panic();
          }
          i = text.next(i);
        }
        let wholeText = whole.toString();
        json.append(if (wholeText == "") { "0" } else { wholeText });
        var fractionDigits = false;
        if (text.hasIndex(i) && text[i] == char'.') {
          i = text.next(i);
          let fraction = new StringBuilder();
          while (text.hasIndex(i) && isDigit(text[i])) {
            fraction.appendCodePoint(text[i]) orelse panic();
            fractionDigits = true;
            i = text.next(i);
          }
          if (fractionDigits) { json.append(".${fraction.toString()}"); }
        }
        // `.`, `-`, and `e5` alone aren't numbers.
        if (!wholeDigits && !fractionDigits) { throw new InvalidValue(text, "not a number") }
        if (text.hasIndex(i) && (text[i] == char'e' || text[i] == char'E')) {
          json.append("e");
          i = text.next(i);
          if (text.hasIndex(i) && (text[i] == char'-' || text[i] == char'+')) {
            if (text[i] == char'-') { json.append("-"); }
            i = text.next(i);
          }
          var exponentDigits = false;
          while (text.hasIndex(i) && isDigit(text[i])) {
            json.appendCodePoint(text[i]) orelse panic();
            exponentDigits = true;
            i = text.next(i);
          }
          if (!exponentDigits) { throw new InvalidValue(text, "not a number") }
        }
        if (text.hasIndex(i)) { throw new InvalidValue(text, "not a number") }
        let value = json.toString().toFloat64() orelse throw new InvalidValue(text, "not a number");
        if (value != value || value == Infinity || value == -Infinity) {
          throw new InvalidValue(text, "not finite")
        }
        value
      }

      public format(value: Float64): String { value.toString() }
    }

    let isDigit(c: Int): Boolean { c >= char'0' && c <= char'9' }

## Strings

`strings` takes any text, including the empty string. Shells complete
it as files, as they do arguments they know nothing about, since text
arguments are so often paths.

    export let strings: ValueType<String> = new StringType(Directive.files);

## Paths

`paths` and `directories` take any text too, as `strings` does, and
say what it names, so shells complete files or only directories. They
don't check the text: what makes a path valid differs by platform, and
whether it exists may change before the program reads it.

    export let paths: ValueType<String> = new StringType(Directive.files);
    export let directories: ValueType<String> = new StringType(Directive.directories);

    class StringType(private directive: Directive) extends ValueType<String> {
      public get expected(): String { expectedIn(new MessageTable()) }
      public expectedIn(messages: MessageTable): String { messages.text("expected.text") }
      public parse(text: String): String throws InvalidValue { text }
      public format(value: String): String { value }
      public complete(partial: String): Completion { new Completion([], directive, "") }
    }

## Choices

`choices(["fast", "slow"])` takes exactly one of the given strings,
matched exactly (case matters). Help lists them, and an error suggests
the nearest when there's one close enough.

    export let choices(allowed: List<String>): ValueType<String> {
      new ChoiceType(allowed)
    }

    class ChoiceType(private allowed: List<String>) extends ValueType<String> {
      public get expected(): String { expectedIn(new MessageTable()) }
      public expectedIn(messages: MessageTable): String {
        messages.text("expected.oneOf", ["choices", messages.orList(allowed)])
      }

      public parse(text: String): String throws InvalidValue {
        for (let s of allowed) {
          if (s == text) { return s; }
        }
        throw new InvalidValue(text, "not one of the choices")
      }

      public format(value: String): String { value }
      public get choices(): List<String> { allowed }
    }

## Booleans from the environment

A flag's environment variable holds `1`, `true`, `yes`, or `on` for
true, and `0`, `false`, `no`, or `off` for false, in any ASCII case.
It isn't exported as a value type, since flags take no value on the
command line.

    let parseBoolean(text: String): Boolean? {
      let lower = asciiLower(text);
      if (lower == "1" || lower == "true" || lower == "yes" || lower == "on") { return true; }
      if (lower == "0" || lower == "false" || lower == "no" || lower == "off") { return false; }
      null
    }

    let asciiLower(text: String): String {
      let sb = new StringBuilder();
      for (var i = String.begin; text.hasIndex(i); i = text.next(i)) {
        let c = text[i];
        sb.appendCodePoint(if (c >= char'A' && c <= char'Z') { c + 32 } else { c }) orelse panic();
      }
      sb.toString()
    }
