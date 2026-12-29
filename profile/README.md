Libraries for running language models on your own computer, from your own code. They're written in Rust, and there are Python and
Node versions too.

**Which one do you want?**

- To run a model from your program: **[tenslib](https://github.com/tenslib/tenslib)** (Rust),
  **[tenslib-python](https://github.com/tenslib/tenslib-python)** or **[tenslib-node](https://github.com/tenslib/tenslib-node)**.
- To put a model server in your own Rust program: **[tensserve](https://github.com/tenslib/tensserve)**.
- To just chat with a model, with no code: **[tensrun](https://github.com/goldnode/tensrun)**, which is built on these.

**The parts,** which also work on their own:

| | |
|---|---|
| [tensformats](https://github.com/tenslib/tensformats) | reads model files: GGUF, safetensors and Hugging Face folders ([Python version](https://github.com/tenslib/tensformats-python)) |
| [tenstok](https://github.com/tenslib/tenstok) | turns text into tokens and back |
| [tenschat](https://github.com/tenslib/tenschat) | fills in chat templates and reads tool calls |
| [tensgrammar](https://github.com/tenslib/tensgrammar) | makes a model stick to a format, such as valid JSON |
| [tensmem](https://github.com/tenslib/tensmem) | looks after memory on the CPU and GPU |
| [tensapi](https://github.com/tenslib/tensapi) | the types for OpenAI's API, and a small client |

The maths is in [tensmath](https://github.com/tensmath/tensmath), and the docs are at [tenslib.org](https://tenslib.org).
