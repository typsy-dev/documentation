<base target="_blank">

# xApi statements
Typsy publishes [xApi](https://xapi.com/statements-101) statements when learners make progress in, or complete, Typsy content.

Typsy customers can subscribe to these statements and save the information in their own Learning Management System (LMS) and/or reporting system (e.g. a data warehouse).

xApi (despite the 'Api' in its name) is **not** an Api hosted by Typsy that you make requests to. It is a standard for describing a JSON message. Typsy **pushes** each statement to an HTTPS endpoint that you host, much like a [Webhook](https://en.wikipedia.org/wiki/Webhook). Typsy does not provide a Learning Record Store (LRS) and does not call the LRS `/statements` API.

## Supported statements
| Object type | `object.definition.type` | Verbs |
|---|---|---|
| Course | `http://xapi.typsy.com/types/course` | progressed, completed |
| Lesson | `http://xapi.typsy.com/types/lesson` | progressed, completed |

Verbs use the [ADL namespace](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Data.md#verb):
- `http://adlnet.gov/expapi/verbs/progressed`
- `http://adlnet.gov/expapi/verbs/completed`

Note the `http` scheme. Match verb IDs exactly; xApi IRIs are compared as strings.

You choose which combinations you receive (e.g. only *Course completed*), and each combination can be sent to a different endpoint.

### When statements are sent
- **progressed** is sent every time a learner's progress is saved and the item is not yet complete. Progress is saved when a video or training card session is saved, when a lesson inside a course progresses, and when a quiz is passed or failed. Expect **many** progressed statements per learner per item. If you only need completions, subscribe to *completed* only.
- A lesson opened but not yet progressed (0%) sends no statement. Its first progress does.
- **completed** for a course is sent once per completion, after the course is complete **and** its Open Badge has been issued. It includes the badge assertion.
- **completed** for a lesson is sent when the lesson is complete.

## Namespaces
Each Typsy IRI resolves to a page that explains it. For example, [http://xapi.typsy.com/course/quiz/min](http://xapi.typsy.com/course/quiz/min) explains the *min* value. `object.id` (`http://xapi.typsy.com/activity/{identifier}`) redirects to the content's page.

## Integration
### Integration overview
1. A learner progresses in or completes a course or lesson in Typsy.
2. Typsy sends the xApi statement (JSON) to the HTTPS endpoint you expose.
3. You process the statement and save the data you need to your internal systems. Mapping the statement's fields to your systems is your responsibility.

Typsy sets up subscriptions for you; there is no self-service screen. A subscription can cover:
- a single account
- all accounts under a corporation or master account
- all learners who complete content from a particular issuer

Contact Typsy to set one up. You will need to provide:
- your endpoint URL(s)
- the object type and verb combinations you want
- your authentication details (see below)

#### Optional anonymisation
Typsy can anonymise statements before sending them. The learner's name, profile link, user identifier and workspace identifier are replaced with one-way hashes. Email, claims, structures, teams and the badge assertion are removed. Job roles and the account fields are kept.

Other mappings (for example, putting a particular claim on the Actor) need development work. Discuss them with Typsy.

### Request format
Each statement is sent as its own request. Statements are never batched into an array.

| | |
|---|---|
| Method | `POST` (`PUT` on request) |
| Content-Type | `application/json` |
| Body | One xApi statement, compact JSON (no whitespace), UTF-8 |

Headers sent with every request:

| Header | Value |
|---|---|
| `X-Typsy-Secret` | Signature of the body (see [Verifying the signature](#verifying-the-signature)) |
| `X-Typsy-Subscriber-Id` | Your subscription's identifier at Typsy |
| `X-Typsy-Subscriber-Type` | The object type: `Course` or `Lesson` |
| `X-Typsy-Environment` | The Typsy environment that sent the statement (`PRODUCTION` for live statements) |
| `X-Typsy-XApi-Transformation` | Sent only when Typsy transforms the statement for your subscription (e.g. anonymisation). Lists the transformations applied |

Typsy can also add fixed query string parameters to your endpoint URL.

### Authentication
Typsy supports these ways to authenticate to your endpoint:

| Method | Details |
|---|---|
| None | Rely on the signature header alone |
| Basic | `Authorization: Basic …` with a username and password you supply |
| Bearer | `Authorization: Bearer …` with a static token you supply. OAuth token exchange (e.g. client credentials) is **not** supported |

Custom API-key headers and mutual TLS are not supported.

#### Verifying the signature
Every request is signed, whichever authentication method you use. Typsy gives you a shared secret when the subscription is created.

`X-Typsy-Secret` is the **lowercase hex** HMAC-SHA256 of the raw request body bytes (UTF-8), keyed with the UTF-8 bytes of the shared secret. To verify a request:
1. Read the raw body bytes **before** parsing the JSON. Re-serialising the JSON will change the bytes.
2. Compute the HMAC-SHA256 of those bytes with the shared secret.
3. Compare the lowercase hex result with the header using a constant-time comparison.

### Customer endpoint requirements
1. Accessible over the internet via HTTPS.
2. Highly available.
3. **Asynchronous:** accept the statement and respond immediately (within a few seconds). Store it, typically on a queue, and process it later.
4. **Idempotent:** the same statement can arrive more than once. A repeated statement `id` is a repeat of the same learner state (see [Identifiers and timestamps](#identifiers-and-timestamps)).
   - Respond `2xx` to a duplicate you accept.
   - Respond `409 Conflict` to reject a duplicate. Typsy treats a 409 as delivered and does not retry it.

### Responses and retries
| Your response | What Typsy does |
|---|---|
| `2xx` | Delivered |
| `409` | Delivered (duplicate rejected by you) |
| `408`, `429`, `5xx`, timeout or connection failure | Retried every 30 seconds, up to 10 attempts |
| Any other `4xx` | Not retried |

Typsy keeps statements it could not deliver and can resend them on request.

**Ordering is not guaranteed.** A retried *progressed* statement can arrive after the *completed* statement for the same item. Use `timestamp` and `result.completion`, not arrival order, to decide the latest state.

### Duplicates and resends
You can receive the same statement again because:
- several progress saves arrived close together;
- a failed delivery was retried;
- Typsy resent statements for a period of time on request;
- Typsy corrected a statement and resent it.

Resent statements are rebuilt from the learner's current state.

## Statement reference
### Identifiers and timestamps
| Field | Meaning |
|---|---|
| `id` | **Completed course:** identifies that completion and stays the same for it. It is the badge's credential identifier, not the assertion identifier in the `badgeassertion` link. **Everything else** (progressed statements, completed lessons): derived from the workspace, the item and the time of the learner's last activity, so it changes whenever the learner makes more progress |
| `stored`, `timestamp` | Completion time for *completed*, last activity time for *progressed*. UTC, ISO 8601, e.g. `2018-11-01T19:03:01.2719736Z`. Parse them as ISO 8601; don't rely on a fixed number of fractional digits |
| `authority` | Always Typsy (`mailto:badges@typsy.com`) |
| `actor.name` | The learner's name |
| `actor.account.name` | The learner's Typsy user identifier. Stable for the life of the user |
| `actor.account.homePage` | The learner's Typsy profile page |

The learner's email address is **not** on the Actor. It is in `context.extensions["http://xapi.typsy.com/user/email"]`.

### Object
| Field | Meaning |
|---|---|
| `object.id` | `http://xapi.typsy.com/activity/{identifier}`. Identifies the content, which is the same for every learner |
| `definition.name.en` | Content name |
| `definition.description.en` | The content's summary text. Can be absent. Its length varies |
| `definition.moreInfo` | Public page for the content |

Activity extensions:

| Extension | Course | Lesson | Meaning |
|---|---|---|---|
| `http://xapi.typsy.com/self-discovery` | ✓ | ✓ | `true` if the learner chose the content themselves; `false` if it was assigned |
| `http://xapi.typsy.com/iteration` | ✓ | ✓ | Attempt number, starting at 1. Increases each time the learner retakes the content |
| `http://xapi.typsy.com/length` | ✓ | ✓ | Content length in **seconds** |
| `http://xapi.typsy.com/issuer/name` | ✓ | ✓ | Content issuer, when known |
| `http://xapi.typsy.com/issuer/identifier` | ✓ | ✓ | Content issuer identifier, when known |
| `http://xapi.typsy.com/badge/expires` | ✓ | ✓ (parent course's badge) | When the badge expires, if there is a badge and it expires |
| `http://xapi.typsy.com/rating` | ✓ | ✓ | The learner's most recent rating: `{"rating": int, "comment": string, "tags": [{"name", "type"}]}`, when they have rated the content |

### Result
| Field | Meaning |
|---|---|
| `completion` | `true` on *completed*, `false` on *progressed* |
| `success` | The **quiz outcome**: `true` when the quiz is passed, `false` otherwise. Present only when a quiz is reported (see below). So a failed quiz attempt on an item still in progress sends `success: false`, and a passed quiz on an item not yet complete sends `success: true` with `completion: false` |
| `duration` | Time the learner has spent on the item, ISO 8601 duration (e.g. `PT28M48S`) |
| `score.raw` | Correct answers in the passing quiz attempt, or in the latest attempt if none passed |
| `score.max` | Number of questions in the quiz |
| `score.min` | Always `0` |
| `score.scaled` | `raw / max`, between 0 and 1. Not rounded |

`success` and `score` are left out when no quiz is reported. `score` is also left out when the quiz has no questions. Numbers in `score` and in the quiz extensions can be written with a decimal point (e.g. `11.0`); read them as numbers.

#### When a quiz is reported
| Item | Quiz reported on |
|---|---|
| Lesson with a quiz | Every statement once the learner has attempted the quiz |
| Course with its own quiz | Every statement once the learner has attempted the quiz |
| Course made of lesson quizzes (no quiz of its own) | The *completed* statement only. *Progressed* statements carry no `success`, `score` or quiz extensions |
| Lesson or course without any quiz | Never |

For a course made of lesson quizzes, the *completed* statement reports the lesson quizzes combined: `success` is `true` when every lesson quiz is passed, and `score` adds up the correct answers and the questions across the lesson quizzes.

#### Progress extensions
Every course and lesson statement carries three progress extensions in `result.extensions`:

| Extension | Meaning |
|---|---|
| `http://xapi.typsy.com/progress/items/completed` | Completed items (integer) |
| `http://xapi.typsy.com/progress/items/total` | Items required to complete (integer) |
| `http://xapi.typsy.com/progress/items/percentage` | Progress as a decimal between 0 and 1 (e.g. `0.75` for 3 of 4 items) |

Items are counted like this:
- **Course:** its lessons, plus 1 for the course quiz if the course has its own quiz.
- **Lesson:** its videos and training cards, plus 1 for the quiz if it has one.

#### Quiz extensions
Quiz extensions are present whenever a quiz is reported (see the table above), **including on progressed statements**. Course statements use `http://xapi.typsy.com/course/quiz/…`; lesson statements use `http://xapi.typsy.com/lesson/quiz/…`.

| Extension suffix | Meaning |
|---|---|
| `attempts` | Number of quiz attempts |
| `raw` | Correct answers in the passing attempt, or in the latest attempt if none passed |
| `max` | Number of questions |
| `min` | The **pass mark**: the number of correct answers needed to pass. This is not the lowest possible score |
| `scaled` | That attempt's result as a decimal between 0 and 1. It can be rounded; use `result.score.scaled` for the exact value |

For a course made of lesson quizzes, the `course/quiz/…` extensions on the *completed* statement describe all its lesson quizzes together:
- `min` is the sum of the lesson pass marks, `max` the sum of the questions, and `raw` the sum of the correct answers in each lesson's passing attempt.
- `attempts` is the average number of attempts per lesson, rounded.
- `scaled` is **not** a percentage. It reflects the average number of attempts: `1` for one attempt, `0.9` for two, `0.8` for three and `0.7` for more. Use `result.score.scaled` for the percentage of correct answers.

`http://specification.openbadges.org/xapi/extensions/badgeassertion` is on **course completed** statements only. It links to the learner's [Open Badge](https://openbadges.org) assertion.

`result.extensions` can contain quiz keys, the badge assertion and the progress keys together; don't depend on the order of keys.

### Context
`platform` is always `Typsy`. `language` is always `en`, which is the language of the name and description fields; it is not the learner's language.

| Extension | Meaning |
|---|---|
| `http://xapi.typsy.com/user/email` | Learner's email address |
| `http://xapi.typsy.com/user/workspace/identifier` | The learner's workspace (their membership of the account) |
| `http://xapi.typsy.com/user/workspace/claims` | `[{"name", "value"}]`: claims you have set for the learner, e.g. your employee ID. Business accounts only, omitted when there are none |
| `http://xapi.typsy.com/user/workspace/structures` | `[{"name"}]`: business accounts only, omitted when there are none |
| `http://xapi.typsy.com/user/workspace/teams` | `[{"name"}]`: business accounts only, omitted when there are none |
| `http://xapi.typsy.com/user/workspace/job-roles` | `[{"name"}]`: omitted when there are none |
| `http://xapi.typsy.com/account/identifier` | Account identifier |
| `http://xapi.typsy.com/account/name` | Account name |
| `http://xapi.typsy.com/account/vanity-name` | Account short name |

**Omitted fields:** fields and extensions with no value are left out, and new extensions may be added in future. Don't rely on a fixed set of keys, and ignore keys you don't recognise.

## Sample statements
### Course completed
A course with its own quiz, passed with 11 of 13 correct answers. The course has 13 lessons plus the quiz, so 14 items.

    {
        "id": "f4178dfb-d61c-4a16-8ab3-5b9fccae7d8c",
        "stored": "2018-11-01T19:03:01.2719736Z",
        "authority": {
            "objectType": "Agent",
            "name": "Typsy",
            "mbox": "mailto:badges@typsy.com"
        },
        "actor": {
            "objectType": "Agent",
            "name": "John Shaker",
            "account": {
                "homePage": "https://www.typsy.com/profile/john-shaker",
                "name": "4db4abe545c74c16bff2c82d45d1a9b8"
            }
        },
        "verb": {
            "id": "http://adlnet.gov/expapi/verbs/completed",
            "display": {
                "en": "completed"
            }
        },
        "object": {
            "objectType": "Activity",
            "id": "http://xapi.typsy.com/activity/788f7f25ba4e4801a438f2108fe2fa0a",
            "definition": {
                "type": "http://xapi.typsy.com/types/course",
                "moreInfo": "https://www.typsy.com/courses/wine-101-for-servers",
                "name": {
                    "en": "Wine 101 for servers"
                },
                "description": {
                    "en": "Mastering wine service is one of the most important and valuable skills a server can possess. The ability to perform tableside wine service with confidence is a guaranteed way to display your professionalism and your knowledge of the different aspects of the hospitality industry. It's also an una..."
                },
                "extensions": {
                    "http://xapi.typsy.com/self-discovery": false,
                    "http://xapi.typsy.com/iteration": 1,
                    "http://xapi.typsy.com/length": 1704,
                    "http://xapi.typsy.com/issuer/name": "Typsy",
                    "http://xapi.typsy.com/issuer/identifier": "736a1901b3ae4a549878e0b7687ba646",
                    "http://xapi.typsy.com/badge/expires": "2024-02-16T02:05:12.4800000Z"
                }
            }
        },
        "result": {
            "completion": true,
            "success": true,
            "duration": "PT28M48S",
            "score": {
                "scaled": 0.8461538461538461,
                "raw": 11,
                "min": 0,
                "max": 13
            },
            "extensions": {
                "http://xapi.typsy.com/course/quiz/attempts": 1,
                "http://xapi.typsy.com/course/quiz/scaled": 0.85,
                "http://xapi.typsy.com/course/quiz/raw": 11,
                "http://xapi.typsy.com/course/quiz/min": 10,
                "http://xapi.typsy.com/course/quiz/max": 13,
                "http://specification.openbadges.org/xapi/extensions/badgeassertion": {"@id": "https://badges.typsy.com/assertion/3c56120d0da646a59cc4b6d0900e0601"},
                "http://xapi.typsy.com/progress/items/completed": 14,
                "http://xapi.typsy.com/progress/items/total": 14,
                "http://xapi.typsy.com/progress/items/percentage": 1
            }
        },
        "context": {
            "platform": "Typsy",
            "language": "en",
            "extensions": {
                "http://xapi.typsy.com/user/email": "john.shaker@sample.com",
                "http://xapi.typsy.com/user/workspace/identifier": "8f98e80195d94516b9007c4d8f785967",
                "http://xapi.typsy.com/user/workspace/claims": [{"name":"customer-employee-id","value":"0123456789"}],
                "http://xapi.typsy.com/user/workspace/structures": [{"name":"Area A"},{"name":"Area B"}],
                "http://xapi.typsy.com/user/workspace/teams": [{"name":"Bar staff"}],
                "http://xapi.typsy.com/user/workspace/job-roles": [{"name":"Barista"}],
                "http://xapi.typsy.com/account/identifier": "53a510e1fc3e49159894206147c8410c",
                "http://xapi.typsy.com/account/name": "Demo Inc",
                "http://xapi.typsy.com/account/vanity-name": "Demo"
            }
        },
        "timestamp": "2018-11-01T19:03:01.2719736Z"
    }

### Course progressed
Same shape as *completed*, with these differences:
- `verb.id` is `http://adlnet.gov/expapi/verbs/progressed`.
- `completion` is `false`.
- `success`, `score` and the quiz extensions appear only once the learner has attempted the course quiz (see [When a quiz is reported](#when-a-quiz-is-reported)).
- The progress extensions show partial progress.
- There is no `badgeassertion`, and usually no `badge/expires`.

This learner has finished 1 of the 13 lessons and has not attempted the quiz yet:

    {
        "id": "90463520-0000-0063-7696-221556238019",
        "stored": "2018-11-01T19:03:01.2719736Z",
        "authority": {
            "objectType": "Agent",
            "name": "Typsy",
            "mbox": "mailto:badges@typsy.com"
        },
        "actor": {
            "objectType": "Agent",
            "name": "John Shaker",
            "account": {
                "homePage": "https://www.typsy.com/profile/john-shaker",
                "name": "4db4abe545c74c16bff2c82d45d1a9b8"
            }
        },
        "verb": {
            "id": "http://adlnet.gov/expapi/verbs/progressed",
            "display": {
                "en": "progressed"
            }
        },
        "object": {
            "objectType": "Activity",
            "id": "http://xapi.typsy.com/activity/788f7f25ba4e4801a438f2108fe2fa0a",
            "definition": {
                "type": "http://xapi.typsy.com/types/course",
                "moreInfo": "https://www.typsy.com/courses/wine-101-for-servers",
                "name": {
                    "en": "Wine 101 for servers"
                },
                "extensions": {
                    "http://xapi.typsy.com/self-discovery": false,
                    "http://xapi.typsy.com/iteration": 1,
                    "http://xapi.typsy.com/length": 1704,
                    "http://xapi.typsy.com/issuer/name": "Typsy",
                    "http://xapi.typsy.com/issuer/identifier": "736a1901b3ae4a549878e0b7687ba646"
                }
            }
        },
        "result": {
            "completion": false,
            "duration": "PT6M12S",
            "extensions": {
                "http://xapi.typsy.com/progress/items/completed": 1,
                "http://xapi.typsy.com/progress/items/total": 14,
                "http://xapi.typsy.com/progress/items/percentage": 0.0714285714285714
            }
        },
        "context": {
            "platform": "Typsy",
            "language": "en",
            "extensions": {
                "http://xapi.typsy.com/user/email": "john.shaker@sample.com",
                "http://xapi.typsy.com/user/workspace/identifier": "8f98e80195d94516b9007c4d8f785967",
                "http://xapi.typsy.com/account/identifier": "53a510e1fc3e49159894206147c8410c",
                "http://xapi.typsy.com/account/name": "Demo Inc",
                "http://xapi.typsy.com/account/vanity-name": "Demo"
            }
        },
        "timestamp": "2018-11-01T19:03:01.2719736Z"
    }

### Lesson statements
Lesson statements use the same structure as course statements. The differences:
- `object.definition.type` is `http://xapi.typsy.com/types/lesson`.
- `moreInfo` is `https://www.typsy.com/lessons/{slug}`.
- `success`, `score` and the quiz extensions report the lesson's own quiz, and use `http://xapi.typsy.com/lesson/quiz/…`.
- The progress extensions count the lesson's videos and training cards, plus 1 for its quiz.
- There is no `badgeassertion`. `badge/expires` is the parent course's badge expiry, when there is one.

A lesson with 3 videos and a quiz, completed after passing the quiz with 4 of 5 correct answers (`object`, `actor` and `context` as above):

    "result": {
        "completion": true,
        "success": true,
        "duration": "PT9M30S",
        "score": {
            "scaled": 0.8,
            "raw": 4,
            "min": 0,
            "max": 5
        },
        "extensions": {
            "http://xapi.typsy.com/lesson/quiz/attempts": 2,
            "http://xapi.typsy.com/lesson/quiz/scaled": 0.8,
            "http://xapi.typsy.com/lesson/quiz/raw": 4,
            "http://xapi.typsy.com/lesson/quiz/min": 4,
            "http://xapi.typsy.com/lesson/quiz/max": 5,
            "http://xapi.typsy.com/progress/items/completed": 4,
            "http://xapi.typsy.com/progress/items/total": 4,
            "http://xapi.typsy.com/progress/items/percentage": 1
        }
    }

## Changes
### 2026-12-09: quiz-based result and progress extensions
- `result.success` and `result.score` now report the **quiz**: `success` is the quiz outcome and `score` is correct answers out of questions. Before, `success` repeated `completion` and `score` counted steps completed.
- Progress moved to the new `http://xapi.typsy.com/progress/items/…` result extensions.
- `object.definition.interactionType` is no longer sent.
- The `X-Typsy-Secret` signature is computed over the UTF-8 bytes of the body. Bodies that contain only ASCII characters sign the same as before.

Subscriptions set up before this change keep receiving the previous result shape (`success` equal to `completion`, the steps-completed `score`, `interactionType: "choice"`, no progress extensions) until you ask Typsy to move them to the new shape. New subscriptions get the shape described on this page.
