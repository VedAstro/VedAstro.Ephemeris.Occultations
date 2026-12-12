# VedAstro Ephemeris · Lunar Occultation Times & Contacts

Find when the Moon passes in front of a planet or fixed star, globally or from a particular location. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-Lunar-Occultation-Times-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `global-mars` | When did the Moon pass in front of Mars in December 2022? | Read the event and location of the global maximum. |
| `previous-mars` | How do I search back from the end of December? | Check the event returned by a previous-event search. |
| `local-mars` | Could an observer near Los Angeles see an event in that December window? | Look for local contacts. A null event means no local match was found in the search window. |

For the first scenario, the SDK calls `EphemerisOccultations` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

```json
{
  "time": "2022-12-01T00:00:00Z",
  "objectName": "Mars",
  "operation": "Next",
  "maxDays": 30
}
```

## Run it with an SDK

Run the commands from this repository. Replace `global-mars` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py global-mars
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs global-mars
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java global-mars
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . global-mars
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart global-mars
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php global-mars
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.
