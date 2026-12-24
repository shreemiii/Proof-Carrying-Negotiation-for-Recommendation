# Running the experiments

The full run covers every MovieLens-100K user and makes several Gemini calls per user, so it is slow on one process. You can split it up locally or run it in Google Colab.

## Split the run on your own machine

Finish the data steps in the [README](README.md#run-it) first. Then open four terminals and give each one a share of the users:

```bash
python scripts/step2_run_pcnrec.py --config config/config.yaml --run_id exp1 --shard 0/4
```

Use `1/4`, `2/4` and `3/4` in the other three. In our runs this cut about 3 hours to about 45 minutes.

## Use Google Colab

1. Open [`pcn_rec_experiment.ipynb`](pcn_rec_experiment.ipynb) in Colab.
2. Add your key under **Secrets** as `GEMINI_API_KEY`.
3. Run the cells in order. `MAX_USERS` is 50 for a quick look; set it to `None` for the full run.
4. If LightFM will not install on Colab's newer Python, do the data steps on your own machine and upload the `outputs` folder.
5. Copy the `outputs` folder to Google Drive before the session ends, because Colab deletes it.
