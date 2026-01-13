# CLI Reference

## `mcode --help`

```text
[1m                                                                                [0m
[1m [0m[1;33mUsage: [0m[1mmcode [OPTIONS] COMMAND [ARGS]...[0m[1m                                      [0m[1m [0m
[1m                                                                                [0m
 mCode benchmarking harness.                                                    
                                                                                
[2m╭─[0m[2m Options [0m[2m───────────────────────────────────────────────────────────────────[0m[2m─╮[0m
[2m│[0m [1;36m-[0m[1;36m-verbose[0m  [1;32m-v[0m        Show Mellea INFO logs                                   [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-help[0m               Show this message and exit.                             [2m│[0m
[2m╰──────────────────────────────────────────────────────────────────────────────╯[0m
[2m╭─[0m[2m Commands [0m[2m──────────────────────────────────────────────────────────────────[0m[2m─╮[0m
[2m│[0m [1;36mresults [0m[1;36m [0m Query pass rates from the results DB.                              [2m│[0m
[2m│[0m [1;36mbench   [0m[1;36m [0m                                                                    [2m│[0m
[2m╰──────────────────────────────────────────────────────────────────────────────╯[0m
```

## `mcode results --help`

```text
[1m                                                                                [0m
[1m [0m[1;33mUsage: [0m[1mmcode results [OPTIONS][0m[1m                                                [0m[1m [0m
[1m                                                                                [0m
 Query pass rates from the results DB.                                          
                                                                                
[2m╭─[0m[2m Options [0m[2m───────────────────────────────────────────────────────────────────[0m[2m─╮[0m
[2m│[0m [1;36m-[0m[1;36m-db[0m                     [1;33mPATH                [0m  SQLite DB path                [2m│[0m
[2m│[0m                                                [2m[default:                    [0m [2m│[0m
[2m│[0m                                                [2mexperiments/results/results.…[0m [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-benchmark[0m              [1;33mTEXT                [0m                                [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-model[0m                  [1;33mTEXT                [0m                                [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-backend[0m                [1;33mTEXT                [0m                                [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-samples[0m                [1;33mINTEGER RANGE [x>=1[0m[1;2;33m][0m                                [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-debug[0m[1;36m-iters[0m            [1;33mINTEGER RANGE [x>=0[0m[1;2;33m][0m                                [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-timeout[0m                [1;33mINTEGER RANGE [x>=1[0m[1;2;33m][0m                                [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-compare[0m[1;36m-samples[0m        [1;33m                    [0m                                [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-retrieval[0m              [1;33mTEXT                [0m                                [2m│[0m
[2m│[0m [1;36m-[0m[1;36m-help[0m                   [1;33m                    [0m  Show this message and exit.   [2m│[0m
[2m╰──────────────────────────────────────────────────────────────────────────────╯[0m
```

## `mcode bench --help`

```text
[1m                                                                                [0m
[1m [0m[1;33mUsage: [0m[1mmcode bench [OPTIONS] COMMAND [ARGS]...[0m[1m                                [0m[1m [0m
[1m                                                                                [0m
[2m╭─[0m[2m Options [0m[2m───────────────────────────────────────────────────────────────────[0m[2m─╮[0m
[2m│[0m [1;36m-[0m[1;36m-help[0m          Show this message and exit.                                  [2m│[0m
[2m╰──────────────────────────────────────────────────────────────────────────────╯[0m
[2m╭─[0m[2m Commands [0m[2m──────────────────────────────────────────────────────────────────[0m[2m─╮[0m
[2m│[0m [1;36mhumaneval     [0m[1;36m [0m                                                              [2m│[0m
[2m│[0m [1;36mmbpp          [0m[1;36m [0m                                                              [2m│[0m
[2m│[0m [1;36mswebench-lite [0m[1;36m [0m                                                              [2m│[0m
[2m╰──────────────────────────────────────────────────────────────────────────────╯[0m
```

## `mcode bench humaneval --help`

```text
[1m                                                                                [0m
[1m [0m[1;33mUsage: [0m[1mmcode bench humaneval [OPTIONS][0m[1m                                        [0m[1m [0m
[1m                                                                                [0m
[2m╭─[0m[2m Options [0m[2m───────────────────────────────────────────────────────────────────[0m[2m─╮[0m
[2m│[0m [31m*[0m  [1;36m-[0m[1;36m-model[0m                            [1;33mTEXT              [0m  Mellea model id    [2m│[0m
[2m│[0m                                                           [2;31m[required]     [0m    [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-backend[0m                          [1;33mTEXT              [0m  Mellea backend     [2m│[0m
[2m│[0m                                                           name               [2m│[0m
[2m│[0m                                                           [2m[default: ollama] [0m [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-samples[0m                          [1;33mINTEGER RANGE     [0m  [2m[default: 1][0m       [2m│[0m
[2m│[0m                                       [1;33m[x>=1[0m[1;2;33m][0m[1;33m            [0m                     [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-debug[0m[1;36m-iters[0m                      [1;33mINTEGER RANGE     [0m  [2m[default: 0][0m       [2m│[0m
[2m│[0m                                       [1;33m[x>=0[0m[1;2;33m][0m[1;33m            [0m                     [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-timeout[0m                          [1;33mINTEGER RANGE     [0m  [2m[default: 60][0m      [2m│[0m
[2m│[0m                                       [1;33m[x>=1[0m[1;2;33m][0m[1;33m            [0m                     [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-retrieval[0m      [1;35m-[0m[1;35m-no[0m[1;35m-retrieval[0m    [1;33m                  [0m  [2m[default:         [0m [2m│[0m
[2m│[0m                                                           [2mno-retrieval]     [0m [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-db[0m                               [1;33mPATH              [0m  [2m[default:         [0m [2m│[0m
[2m│[0m                                                           [2mexperiments/resul…[0m [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-limit[0m                            [1;33mINTEGER RANGE     [0m                     [2m│[0m
[2m│[0m                                       [1;33m[x>=1[0m[1;2;33m][0m[1;33m            [0m                     [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-help[0m                             [1;33m                  [0m  Show this message  [2m│[0m
[2m│[0m                                                           and exit.          [2m│[0m
[2m╰──────────────────────────────────────────────────────────────────────────────╯[0m
```

## `mcode bench mbpp --help`

```text
[1m                                                                                [0m
[1m [0m[1;33mUsage: [0m[1mmcode bench mbpp [OPTIONS][0m[1m                                             [0m[1m [0m
[1m                                                                                [0m
[2m╭─[0m[2m Options [0m[2m───────────────────────────────────────────────────────────────────[0m[2m─╮[0m
[2m│[0m [31m*[0m  [1;36m-[0m[1;36m-model[0m                            [1;33mTEXT              [0m  Mellea model id    [2m│[0m
[2m│[0m                                                           [2;31m[required]     [0m    [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-backend[0m                          [1;33mTEXT              [0m  Mellea backend     [2m│[0m
[2m│[0m                                                           name               [2m│[0m
[2m│[0m                                                           [2m[default: ollama] [0m [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-samples[0m                          [1;33mINTEGER RANGE     [0m  [2m[default: 1][0m       [2m│[0m
[2m│[0m                                       [1;33m[x>=1[0m[1;2;33m][0m[1;33m            [0m                     [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-debug[0m[1;36m-iters[0m                      [1;33mINTEGER RANGE     [0m  [2m[default: 0][0m       [2m│[0m
[2m│[0m                                       [1;33m[x>=0[0m[1;2;33m][0m[1;33m            [0m                     [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-timeout[0m                          [1;33mINTEGER RANGE     [0m  [2m[default: 60][0m      [2m│[0m
[2m│[0m                                       [1;33m[x>=1[0m[1;2;33m][0m[1;33m            [0m                     [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-retrieval[0m      [1;35m-[0m[1;35m-no[0m[1;35m-retrieval[0m    [1;33m                  [0m  [2m[default:         [0m [2m│[0m
[2m│[0m                                                           [2mno-retrieval]     [0m [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-db[0m                               [1;33mPATH              [0m  [2m[default:         [0m [2m│[0m
[2m│[0m                                                           [2mexperiments/resul…[0m [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-limit[0m                            [1;33mINTEGER RANGE     [0m                     [2m│[0m
[2m│[0m                                       [1;33m[x>=1[0m[1;2;33m][0m[1;33m            [0m                     [2m│[0m
[2m│[0m    [1;36m-[0m[1;36m-help[0m                             [1;33m                  [0m  Show this message  [2m│[0m
[2m│[0m                                                           and exit.          [2m│[0m
[2m╰──────────────────────────────────────────────────────────────────────────────╯[0m
```
