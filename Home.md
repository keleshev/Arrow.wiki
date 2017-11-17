```
$ arrow
arrow --seed=96be0d56fa
..........................................

$ arrow --tag="slow && not windows"
arrow --seed=96be0d56fa --tag=slow
..........................................
```


* Randomized test execution to weed out order dependance bugs
  * --seed for deterministic execution
  * Print seed for reproducibility
* Color output, --color=(always|never|auto)
  * Code syntax highlighting
* Tags with boolean syntax --tags="slow && not windows"
* Rspec's --bisect
* Re-run only failures --only-failures

```
$ arrow --only-failures
arrow --seed=234ab234fe "test named this" "test named that"
....
```

* --fail-fast
* --profile
* Random order in parallel to weed out threading bugs
* Capture stdout/stderr and display only on failure
* Fixtures?
  * Temp file/dir


```
try%assert f()
with SomeError _ -> pass


match f () with
| value -> error
| exception Exc _ -> ok
```
