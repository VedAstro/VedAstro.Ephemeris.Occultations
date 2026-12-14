# 🌑 Lunar Occultations · VedAstro Ephemeris

![The December 2022 Moon and Mars occultation timeline](./docs/example.png)

Find when the Moon passes in front of a planet or star. Search event dates, inspect contact times, and try local searches with VedAstro SDK examples.

**[Try the API builder ↗](https://vedastro.org/Swiss-Ephemeris-Lunar-Occultation-Times-Free-API-Builder.html)** · [Pick a scenario](#-pick-a-scenario) · [Run an example](#-run-an-example) · [Read a result](#-read-a-result)

## When will Mars disappear behind the Moon?

A lunar occultation happens when the Moon moves across our line of sight to a more distant star or planet. Two observers can see the Moon against slightly different backgrounds. One may see Mars disappear behind the lunar limb while the other sees a close pass. [IOTA’s guide to timing disappearances and reappearances](https://occultations.org/observing/observing-basics/).

### Planning an observing session

Run the December 2022 Mars example to locate the event worldwide. Then add your observing latitude and longitude to the request JSON and repeat the search. Use the available local contacts to decide when to start recording. Maximum marks the closest alignment, while disappearance and reappearance are the moments an observer can time.

For a production integration, see [API pricing and key purchase options](https://vedastro.org/Developer-API-Pricing.html).

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py global-mars
```

**Node.js 22+**

```sh
npm ci
node run.cjs global-mars
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **When did the Moon pass in front of Mars in December 2022?**
   Run `global-mars`. Read the event and location of the global maximum.

2. **How do I search back from the end of December?**
   Run `previous-mars`. Check the event returned by a previous-event search.

3. **Could an observer near Los Angeles see an event in that December window?**
   Run `local-mars`. Look for local contacts. A null event means no local match was found in the search window.

4. **Can I find the Mars occultation when I start my search weeks earlier?**
   Run `longer-search`. Compare the event with the shorter search. The search window must cover the date.

5. **What did the Mars occultation look like near its maximum?**
   Run `before-the-event`. Read the obscuration fraction and other instantaneous attributes for this time.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 📊 Read a result

**When did the Moon pass in front of Mars in December 2022?**

Read the event and location of the global maximum. Here is a shortened result from the live API. Decimals are rounded for readability.

```json
{
  "object": "Mars",
  "event": {
    "utc": {
      "year": 2022,
      "month": 12,
      "day": 8,
      "hour": 4,
      "minute": 14,
      "second": 13.34909
    }
  },
  "maximumLocation": {
    "longitudeDegrees": -77.81975104,
    "latitudeDegrees": 60.30584229
  }
}
```

<details>
<summary>See the inputs for this request</summary>

The SDK calls `EphemerisOccultations` with these inputs.

```json
{
  "time": "2022-12-01T00:00:00Z",
  "objectName": "Mars",
  "operation": "Next",
  "maxDays": 30
}
```

</details>

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java global-mars
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . global-mars
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart global-mars
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php global-mars
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)
