# Can a model learn my music taste?

I built [777 Radio](https://www.777radio.space), an app that picks songs for your photos. It works because I tagged around 160 songs by hand with moods, places and colors, like *night drive*, *café* or *pink*.

For my machine learning class (CS156 at Minerva), I tried to teach models to tag songs the way I do. Then I had AI compose new songs for my photos.

## What I found

**AI-composed songs were my favorite and my least favorite.** For 20 photos, I ranked three unlabeled clips: one composed by AI, one picked by matching tags, and one random song. The composed clip was my favorite 11 times and my least favorite 8 times. It did well on photos with a clear sound, like clubs, rain or a fireplace, and badly on "clean girl" and night-city photos.

**Matching by tags lost to a random song on 13 of 20 photos.** The tags matched how the photo looked, but the song didn't sound right for it.

**You can hear *romantic*, but you can't hear *pink*.** Models could pick up tags about mood and energy from the audio. Tags about colors, fashion and places stayed close to random guessing.

**Simple models won.** Working only from the audio, my first models scored about twice as high as random guessing. Later, a plain logistic regression on pretrained audio embeddings beat the neural networks I trained.

These are small experiments with one listener, me. The listening test results aren't statistically significant, and AI clips can sound different enough to give themselves away.

## Notebooks

Each one has its code, charts and results saved, so you can read it without running anything.

| | Question | Methods |
|---|---|---|
| [**Pipeline 1**](CS156_Pipeline.ipynb) | Can a model predict my tags from audio? | librosa features, CLAP, logistic regression, decision trees, SVM, kNN |
| [**Pipeline 2**](pipeline2_CS156_Pipeline2.ipynb) | Does listening to more of each song help? | Audio chunks, augmentation, XGBoost, self-attention, CNN, HMM |
| [**Pipeline 3 (final)**](CS156_Pipeline3.ipynb) | Can AI compose a song for my photo? | MusicGen, CLIP, CLAP, blind listening test |

There's also an [early exploration notebook](777_radio_exploration.ipynb) from before I trained any models.

## Data

[`music-dataset.csv`](music-dataset.csv) has the songs and the tags I wrote for them. The songs and photos aren't included for copyright reasons, so the notebooks can't be fully re-run from this repo alone.
