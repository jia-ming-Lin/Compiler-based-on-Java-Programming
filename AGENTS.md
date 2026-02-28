# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a Java compiler for a custom image-processing language (COP5556 Spring 2018). The pipeline: Scanner → Parser → TypeChecker → CodeGenerator (JVM bytecode via ASM). All source files are in package `cop5556sp18` at the repo root, with AST nodes in `cop5556sp18.AST` (the `AST/` subdirectory).

### Build & run

There is no build tool (no Maven/Gradle/Ant). Compilation uses `javac` directly with JARs in `lib/`.

**Directory structure gotcha:** Source files live at the repo root but declare `package cop5556sp18;`. To compile, create a symlink `ln -sf /workspace /tmp/cop5556sp18` and compile from `/tmp`:

```bash
cd /tmp && javac -encoding ISO-8859-1 \
  -cp /workspace/lib/junit-4.13.2.jar:/workspace/lib/hamcrest-core-1.3.jar:/workspace/lib/asm-9.7.1.jar:/workspace/lib/asm-util-9.7.1.jar:. \
  -d /workspace/out \
  cop5556sp18/AST/*.java cop5556sp18/*.java
```

The `-encoding ISO-8859-1` flag is required because `TypeCheckerTest.java` contains non-UTF-8 characters.

### Running tests

All tests use JUnit 4. The classpath must include `out/` and the JARs in `lib/`.

```bash
# Non-display tests (Scanner, Parser, TypeChecker):
java -cp /workspace/out:/workspace/lib/junit-4.13.2.jar:/workspace/lib/hamcrest-core-1.3.jar:/workspace/lib/asm-9.7.1.jar:/workspace/lib/asm-util-9.7.1.jar \
  org.junit.runner.JUnitCore cop5556sp18.ScannerTest

# CodeGenTest requires a display (Xvfb or similar):
Xvfb :99 -screen 0 1024x768x24 &
DISPLAY=:99 java -cp /workspace/out:/workspace/lib/junit-4.13.2.jar:/workspace/lib/hamcrest-core-1.3.jar:/workspace/lib/asm-9.7.1.jar:/workspace/lib/asm-util-9.7.1.jar \
  org.junit.runner.JUnitCore cop5556sp18.CodeGenTest
```

Test suites: `ScannerTest`, `SimpleParserTest`, `ParserTest`, `TypeCheckerTest`, `CodeGenTest`.

### Known pre-existing test failures

- `ScannerTest.testcase1` — assertion mismatch (expected 1, was 2)
- `ParserTest.testcase2` — syntax exception
- `TypeCheckerTest.testScope0` — expected SemanticException not thrown
- `CodeGenTest.writeTest` / `FunctionExpressionWithArgLit` — hardcoded Windows paths (`C:\Users\jiaminglin\...`)

### Dependencies (in `lib/`)

- `junit-4.13.2.jar`, `hamcrest-core-1.3.jar` — JUnit 4 test framework
- `asm-9.7.1.jar`, `asm-util-9.7.1.jar` — ObjectWeb ASM bytecode library

### Environment notes

- JDK 21 is available on the system and compatible with this codebase.
- `Xvfb` must be running for `CodeGenTest` (image display tests). Start it with `Xvfb :99 -screen 0 1024x768x24 &` and set `DISPLAY=:99`.
- The `lib/` and `out/` directories are gitignored build artifacts, recreated by the update script.
