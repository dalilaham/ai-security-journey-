# PyTorch & How Models Work (plain-language notes)

Just enough model internals to do security work: load, run, and inspect models. Written
plainly. The security tie-in: these mechanics are what attacks like OWASP LLM09 (Vector &
Embedding Weaknesses) target.

## Words become vectors (embeddings)
- A token ID is just a label ("dog" = 572) — no meaning.
- An **embedding** turns a word into a **vector** (list of numbers) that captures meaning.
- Similar words get similar vectors and land near each other; unrelated words land far apart.
  dog ≈ cat; pizza far from both. The vector is much more than an ID.

## Why weights/embeddings start with `randn`, not `rand`
- `rand` → only positive (0–1). `randn` → spread around zero (±).
- Weights should start **centered on zero**. If all start positive, neurons push the same way,
  values blow up, and the network gets stuck.
- Real models also **scale** the start (√(1/n), via Xavier/Kaiming) so the signal doesn't
  explode or die with depth. `nn.Linear` does this for you.
- Takeaway: zero-centered (`randn`) + scaled = healthy start.

## Comparing two words
- Measure relatedness with **cosine similarity** or a **dot product**. PyTorch:
  `F.cosine_similarity(a, b)`.
- A word isn't "+/−"; each vector is a mix. The **comparison** is what's positive/negative:
  related → high positive; unrelated → near zero; opposite → negative.

## Attention (how a model compares words while running)
- Each word makes two versions of itself (via different learned weights):
  - **Query** = "what am I looking for?"  · **Key** = "what do I offer?"
- Attention score = one word's **query** · another word's **key**.
- **Directional:** dog→pizza and pizza→dog are computed separately and can differ.
- Every word compares against **every** word, **including itself** — self-comparison lets a
  word keep its own meaning instead of being overwritten.

## Stored vs computed
- **Stored / fixed** after training: the embeddings and the query/key weights.
- **Computed on the fly** per input (then discarded): queries, keys, and attention scores.
- That's why the same word behaves differently in different sentences — meaning is stored,
  relationships are recomputed each run.
- Flowing through the layers, a word's vector **absorbs context**: "bank" in "river bank" ends
  up different from "bank" in "money bank," though the starting embedding is the same.

## Scope (staying on track)
- **Learn well:** tensors/shapes, the training loop (forward → loss → backward → step),
  `nn.Module`, loading/running a model, reading/saving weights.
- **Know it exists, look up later:** init math, optimizer internals, autograd details.
- Goal: enough PyTorch to load models, feed them adversarial inputs, and later write evals —
  not to hand-build deep networks.

## Naming conventions (to prevent bugs)
Python is **case-sensitive** — `X` and `x`, `Y_train` and `y_train` are different variables.
(Learned the hard way: a stray capital `Y_train` pulled stale data into a plot and broke it.)

**General (PEP 8):**
- variables & functions → `snake_case` (`train_loss`, `plot_predictions`)
- constants → `UPPER_SNAKE_CASE` (`LEARNING_RATE`, `EPOCHS`)
- classes → `PascalCase` (`LinearRegressionLayer`)
- single letters only for the conventional ones below and loop counters

**ML/PyTorch convention:**
- **Capital `X`** = input features (matrix / 2D): `X`, `X_train`, `X_test`.
- **lowercase `y`** = labels/targets (vector): `y`, `y_train`, `y_test`.
- There is **no capital `Y`** — if you type one, it's a bug. Capital is only ever for `X`.
- predictions → `y_pred` (train) / `test_pred` (test). Pick one style and reuse it.
- model instance → `snake_case` (`model_1`); don't name a variable `optim` (shadows `torch.optim`) — use `optimizer`.

**Habits that prevent these bugs:**
1. Let autocomplete type names — no case typos.
2. Don't use globals as function defaults; default to `None` and pass values in.
3. In notebooks, "Restart & Run All" to clear stale variables from earlier cells.
4. Use a linter (Ruff / Pylint) — it flags undefined names like `Y_train` instantly.
