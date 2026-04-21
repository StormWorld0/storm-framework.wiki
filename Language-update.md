## Update the language used

Hello🐧,

I used to only use Python language for reasons of convenience, But now that the Storm-Framework is growing, I realize that I can't do everything with just one high-level language like Python, there are some very memory specific issues if I force Lython on all the logic, As a result, I now use low-level languages like Rust for speed and memory safety🙂.

I think as Storm continues to develop, and pass through all obstacles of bugs, errors, anomalies, finally I can feel the success where when Storm uses some low level languages for specific logic the results are extraordinary, even I myself still can't believe he can be like this😅.

Even for module creation, I don't recommend you to just focus on using Python language, use Python only for orchestrator only, use specific language according to module logic, for example, if the module focuses on network and speed, you can use Golang, I think this is very efficient.

I have also provided Makefile templates in example/makefile. I have prepared several templates, you just follow and adjust, so that when compiling it runs smoothly and don't forget to test it first in your local lab before sending the PR to Storm production😋.