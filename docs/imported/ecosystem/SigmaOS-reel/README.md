    # SigmaOS-reel

    Vertical short-video reel player

    Part of the **SigmaOS** sovereign operating-system ecosystem — a multi-repository
    distribution modelled on Linux Mint and Omarchy Linux. See the parent
    [`SigmaOS`](https://github.com/AaryanSinghChauhan09/SigmaOS) repository for the
    full component index.

    ## Upstream inspirations
    - https://github.com/omacom/omareel

    ## Design principles applied
    - **Defensive Programming**
- **Fail-Fast**
- **KISS**
- **Least Astonishment**
- **Deterministic Testing**

    ## Usage
    Verbs: `feed, next-plan, speed, loop`

    ```
    $ sigma-reel feed feed.txt
1. Morning Espresso (18.0s) https://cdn.example.com/reels/espresso.mp4
$ sigma-reel next-plan feed.txt --cursor 2
next -> #0 Morning Espresso (wrapped)
$ sigma-reel speed --action faster --current 1
1.25
$ sigma-reel loop --times 3 --shuffle
--loop-playlist=3 --shuffle

    ```

    ## Build & test
    ```
    make build
    make test
    ```

    ## Licence
    GNU General Public License v3.0 (FOSS).
