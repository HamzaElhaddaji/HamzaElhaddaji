## Hamza Elhaddaji <sub> / Kanami</sub>

[`C99`](https://github.com/HamzaElhaddaji/C-data-structures)  ·  [`Python`](https://github.com/HamzaElhaddaji?tab=repositories&language=python)  ·  [`Penguin PRs`](https://github.com/Maaskk/penguin-code-governance/pulls?q=is%3Apr+author%3AHamzaElhaddaji)

### What comes out first?

From [my C learning guide](https://github.com/HamzaElhaddaji/C-data-structures/blob/main/docs/learning-guide.md). Put the same three numbers into a queue and a stack, then empty both.

```c
const int values[] = {5, 5, -1};
```

<details>
<summary>Show the output</summary>

```text
Queue:  5  5 -1
Stack: -1  5  5
```

The queue gives you the oldest item first. The stack gives you the newest. Try moving `-1` to the middle and the two outputs look identical.

</details>

### Elsewhere in my code

**[Turbofan maintenance](https://github.com/HamzaElhaddaji/AI-Predictive-Maintenance-Agent)**  
Given a turbofan’s sensor readings, can you tell if it’s in its last 30 cycles? I used the PHM08 dataset to test that.

**[Social Ear](https://github.com/HamzaElhaddaji/social-ear)**  
Run `python -m app.demo` to try it with sample conversations. Pick a sentiment score and read the messages behind it.

**[Penguin #7](https://github.com/Maaskk/penguin-code-governance/pull/7)**  
I worked on offline copies of the CPE dictionary so reviewers can check which product versions a vulnerability affects.
