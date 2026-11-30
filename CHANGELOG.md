CHANGELOG
=========

0.7.3
-----

 * Support symfony/ai-mate 0.15

0.7.2
-----

 * Support symfony/ai-mate 1.0.0-BETA1

0.7.1
-----

 * Support symfony/ai-mate 0.14

0.7.0
-----

 * Group reported failures by cause instead of listing every failing test, with the full messages reachable through a new `phpunit-run-detail` tool by run id
 * Add a `phpunit-test-run` skill covering run scoping, result reading, and the limits of test discovery
 * Support symfony/ai-mate 0.13
 * Replace the `#[McpTool]` attribute with Mate's native `#[MateTool]`

0.6.0
-----

 * Support symfony/ai-mate 0.12

0.4.0
-----

 * Support symfony/ai-mate 0.11

0.3.0
-----

 * Support symfony/ai-mate 0.8 through 0.10

0.2.0
-----

 * Simplify test execution by replacing the split suite, file, and method tools with one run tool
 * Reduce output modes to default, summary, and detailed
 * Improve tool and parameter descriptions for generated schemas
 * Align extension documentation and instructions with the simplified tool inventory

0.1.0
-----

 * Add PHPUnit test execution tools (run suite, file, method)
 * Add test discovery and listing tool
 * Add TOON formatter for ~40-50% token reduction vs raw PHPUnit output
 * Add JUnit XML parsing for structured results
 * Add multiple output modes: toon, summary, detailed, by-file, by-class
 * Add auto-detection of phpunit.xml configuration
 * Add INSTRUCTIONS.md for AI agent guidance
