# Fiddle Tour: Fraudulent Taxi Trip Detection using KNN

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-KNN-orange?logo=scikit-learn&logoColor=white)
![Published](https://img.shields.io/badge/Published-IJNRD%202024-success)
![Conference](https://img.shields.io/badge/Presented-ICADSIS%202022-informational)

A K-Nearest Neighbours (KNN) based route-matching system that detects taxi fare fraud on local, unmetered routes in and around Tirunelveli, Tamil Nadu, India. The system takes the route a passenger selects, matches it to the closest known route in a curated dataset, looks up that route's real distance and fair price per kilometre, and then judges whether the fare a driver asks for is an overcharge.

## Overview

Many local taxi routes around Tirunelveli are not metered, so passengers have no reliable way to know what a fair fare should be. Fiddle Tour addresses this with a small, curated knowledge base of local routes. Each route stores its real distance in kilometres and its fair price per kilometre. A KNN classifier identifies which known route the passenger asked for, the system computes the fair fare from that route's stored values, and a transparent rule compares the fair fare against the price the driver is quoting.

Two ideas sit at the heart of the design:

1. The machine learning part identifies the route. It is framed as an intent-classification problem, the same way a simple chatbot recognises which intent a user typed.
2. The decision part judges the overcharge. It is a plain arithmetic rule, so every fraud verdict can be explained to a passenger in one sentence.

Key characteristics:

- The data is local Tirunelveli-region route data. There are no GPS coordinates and no external map data.
- Routes are represented as short text intents, for example `from:tirunelveli new bus stand, to:tirunelveli old bus stand, through:bypass`.
- Route matching is done in Bag-of-Words feature space using KNN with `k = 1` (single nearest neighbour).
- Fare and fraud logic is transparent arithmetic on top of the KNN match.

## The problem

Unmetered local taxis create an information gap. The driver knows the route and the going rate, the passenger often does not, and that gap is where overcharging happens. Traditional approaches to this kind of problem rely on GPS map-matching, which tends to be suboptimal for sparse or noisy GPS signals and for the tangled local routes that pass through small towns and bypass roads. Fiddle Tour takes a different route: instead of tracking a trajectory, it recognises the intended trip from a curated list of real local routes and looks up the known fair fare for it.

## The intent-classification and KNN approach

The route recognition is modelled exactly like a text-intent classifier in a chatbot. Each route is an intent. The passenger's selected trip is a short sentence. The classifier's job is to map that sentence to the matching intent.

`taxi.json` is an intents file with 55 route entries. Each entry contains:

- `tag`: a route label such as `from:tirunelveli new bus stand, to:tirunelveli old bus stand, through:bypass`.
- `patterns`: the route text used as training input.
- `responses`: an encoded fare string such as `$6$#20#`.

The response encoding is compact:

- The number between the `$` signs is the route distance in kilometres. In `$6$#20#` that is 6 km.
- The number between the `#` signs is the price per kilometre in rupees. In `$6$#20#` that is 20 rupees per km.

The routes are real local trips around Tirunelveli. They cover destinations including Tirunelveli new bus stand, junction, old bus stand, town, samadhanapuram, ktc nagar, high ground, thachanallur, vannarapettai, pettai, NEC college Kovilpatti, PSN college prancheri, alangulam, sankarnagar, papanasam, nagarcoil, madurai, tenkasi, chennai, coimbatore, thoothukudi and tiruchendur, with both directions of most routes included and several "through" options such as bypass, palayamkottai and murugankurichi.

## How training works

The training script (`Taxi fraud detection training.py`) turns the intents file into a trained model:

1. Load `taxi.json` and tokenise each route pattern with `nltk.word_tokenize`.
2. Stem each token with the NLTK `LancasterStemmer`, lowercase it, and drop `?`.
3. Build a sorted, de-duplicated vocabulary of the unique stemmed words, and a sorted list of route labels.
4. Convert each route into a Bag-of-Words vector: a 1 for each vocabulary word present in that route, a 0 for each word absent. Build a matching one-hot output row over the route labels.
5. Save the tuple `(words, labels, training, output)` to `taxi.pickle`.
6. Fit a `KNeighborsClassifier(n_neighbors=1)` from scikit-learn on the Bag-of-Words vectors and their one-hot labels, then pickle the trained model to `knnpickle_file`.

There are no training epochs. KNN is a lazy learner, so training simply stores the labelled points for later comparison.

## How the GUI and fraud detection work

The testing script (`Taxi fraud detection testing.py`) provides a Tkinter GUI titled "Taxi Fault Detection system", sized 700x600 with a white background. It offers:

- A From dropdown, a To dropdown and a Through dropdown, all populated with the local route options.
- A NON AC / AC choice and an Up / Up and Down (round trip) choice.
- A text entry for the price asked by the taxi driver.

On submit, the flow is:

1. Build an input string of the form `from:<From> to:<To> through:<Through>`.
2. Convert it to a Bag-of-Words vector using the saved vocabulary.
3. Ask the KNN model for the nearest matching route tag.
4. Read that route's response string, extract the distance (between the `$` signs) and the price per km (between the `#` signs).
5. Compute the fare:
   - `total = km * price_per_km`
   - AC charge, when AC is selected, is 10 percent of the total (`total / 100 * 10`).
   - Up and Down (round trip) doubles the base fare (`ud = total * 2`).

Fraud rule: with a 50 rupee tolerance buffer, if the price the driver asked is greater than or equal to the fair total plus the AC charge (when AC is selected) plus 50, the system reports "Taxi Fraud detected". Otherwise it reports "Taxi Fraud not detected". Round-trip requests are compared against the doubled fare. If no price is entered, the system just displays the fair fare breakdown.

Worked example: a 6 km route at 20 rupees per km gives a fair total of 120 rupees. With the 50 rupee buffer, any non-AC one-way fare the driver quotes at or above 170 rupees is flagged as fraud.

## Tech stack

- Python 3
- scikit-learn (`KNeighborsClassifier`, k = 1)
- NLTK (`word_tokenize`, `LancasterStemmer`)
- NumPy
- Pickle
- Tkinter
- JSON

## Repository contents

| File | Description |
| --- | --- |
| `Taxi fraud detection training.py` | Loads `taxi.json`, builds the Bag-of-Words vocabulary and vectors, trains the KNN model, saves `taxi.pickle` and `knnpickle_file`. |
| `Taxi fraud detection testing.py` | Tkinter GUI that predicts the route and runs the fare and fraud logic. |
| `taxi.json` | Intents file with 55 local route entries and encoded fares. |
| `taxi.pickle` | Saved `(words, labels, training, output)` from preprocessing. |
| `knnpickle_file` | The pickled trained KNN model. |
| `Fiddle Tour PPT.pptx` | Project presentation. |
| `Fiddle Tour Report.pdf` | Project report. |
| `Miniproject Paper.docx` | Mini project paper. |
| `Project Report.docx` | Full project report. |

## How to run

1. Install the dependencies:

   ```bash
   pip install scikit-learn nltk numpy
   ```

2. Download the NLTK tokeniser data (the scripts call `nltk.download('punkt')` on start):

   ```python
   import nltk
   nltk.download('punkt')
   ```

3. Train the model (this reads `taxi.json` and writes `taxi.pickle` and `knnpickle_file`):

   ```bash
   python "Taxi fraud detection training.py"
   ```

4. Launch the GUI:

   ```bash
   python "Taxi fraud detection testing.py"
   ```

5. Pick a From, To and Through route, choose NON AC / AC and Up / Up and Down, enter the price the driver asked, and submit to see the fare breakdown and the fraud verdict.

## Publication

- "Fiddle Tour: Detection of Fraudulent Taxi Trips using KNN", International Journal of Novel Research and Development (IJNRD / IJDRD), January 2024.
- Presented at the ICADSIS International Virtual Conference, May 2022.
- B.Tech mini project, National Engineering College, India.

## Author

Ramya Subramanian Porselva Bharathi.

This KNN study is the foundation for the later thesis work that uses AdaBoost and XGBoost with trajectory features for the same fraud-detection problem.
