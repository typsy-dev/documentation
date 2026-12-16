<base target="_blank">

# Watch Typsy content in your LMS (SCORM and LTI)
Your learners can watch Typsy content inside your own Learning Management System (LMS), so your LMS stays their single platform. There are two ways to add Typsy content to your LMS:

1. [LTI](#lti), our recommendation when your LMS supports LTI 1.1
2. [SCORM](#scorm), for LMSs that don't support LTI

Both play the content from Typsy and send the learner's result back to your LMS. Neither needs Single Sign On (SSO): SSO is only for learners who sign in to the Typsy platform directly. See [Where you watch Typsy content](README.md).

**Contents**
- [What you can add to your LMS](#what-you-can-add-to-your-lms)
  - [Formats](#formats)
  - [Adding a lesson without its quiz](#adding-a-lesson-without-its-quiz)
  - [How quizzes work in your LMS](#how-quizzes-work-in-your-lms)
  - [What is sent back to your LMS](#what-is-sent-back-to-your-lms)
- [LTI](#lti)
- [SCORM](#scorm)
- [Learner data](#learner-data)
- [Comparing LTI and SCORM](#comparing-lti-and-scorm)

## What you can add to your LMS
### Formats
You choose a format for each piece of Typsy content you add. The formats are the same for LTI and SCORM.

| Format | What the learner gets | Quizzes |
|---|---|---|
| **Course** | The course overview, then each lesson in order: its videos, documents and SmartCards, then the lesson quiz. The course quiz comes last. | Every lesson quiz and the course quiz are included |
| **Lesson** | The lesson overview, then its videos, documents and SmartCards in order, then the lesson quiz | The lesson quiz is always included when the lesson has one |
| **Single item** (shown as a video, document or SmartCard on the SCORM and LTI sites) | One video, document or SmartCard from a lesson | No quiz |
| **Lesson quiz** | Only the lesson's quiz, with no videos | Quiz only. Available only when the lesson has a quiz |
| **Course quiz** | Only the course's quiz | Quiz only. Available only when the course has a quiz |

Playlists can't be added to an LMS. Add their courses and lessons instead.

### Adding a lesson without its quiz
The **Lesson** format always includes the lesson's quiz when the lesson has one. It can't be switched off.

To add a lesson without its quiz, add each of its items (videos, documents and SmartCards) on its own, using the **Single item** format. You can add the **Lesson quiz** on its own as well if you want to use it separately.

### How quizzes work in your LMS
- The learner goes through the content in order. The next step opens only when the current one is finished.
- A quiz is finished only when the learner passes it. If they don't pass, they can take it again.
- The content is complete only when the learner has viewed every item and passed every quiz it contains.

### What is sent back to your LMS
When the learner finishes the content, Typsy sends your LMS:
- **Completion**: completed and passed. Typsy doesn't send a "failed" result, because the learner can retake a quiz until they pass.
- **Score** out of 100:
  - **Course with a course quiz:** the learner's course quiz score.
  - **Lesson, or course without a course quiz:** 100, reduced when the learner needed more than one attempt to pass its quizzes.
  - **Single item:** 100.
- **Time spent** (SCORM only).

If the learner leaves before the end, your LMS shows the content as incomplete. They can return to it later.

## LTI
LTI (Learning Tools Interoperability) is supported by many LMSs. We recommend it over SCORM.

Typsy supports **LTI 1.1**. LTI 1.3 (LTI Advantage) is not currently supported. If your LMS offers both, choose LTI 1.1.

### What you get
- Typsy courses, lessons, items and quizzes added as activities in your LMS, in any of the [formats](#formats).
- Learners launch straight into Typsy content from your LMS.
- Scores are sent back to your LMS gradebook.
- In Moodle and Canvas, you can pick Typsy content from inside your LMS using the Typsy content selector.

### Setting up LTI
1. **Contact us** with the name of your LMS and its web address(es), e.g. `yourcompany.lms-example.com`. We will set up an LTI key for your account. Each LTI key is for one LMS, and a SCORM key cannot be used for LTI.
2. **Sign in to the Typsy LTI site** at https://lti.typsy.com as your account administrator.
3. **Open Documentation.** It has step-by-step setup instructions for your LMS, already filled in with your account's launch URL, consumer key and shared secret.
4. **Follow the instructions in your LMS.** Then add Typsy content using the content selector in your LMS, or the launch URLs on the **Courses** and **Lessons** pages of the LTI site.

On a lesson's page, the LTI site gives you a launch URL for the whole lesson, and one for each of its items and its quiz.

We recommend testing in a sandbox or test copy of your LMS first, if you have one.

### Supported LMSs
The LTI site currently has setup instructions for **Moodle** and **Canvas**. Typsy also works with other LMSs that support LTI 1.1, but each LMS has to be configured on our side first. If yours isn't one we already support, contact us and we'll add it.

## SCORM
SCORM is supported by most LMSs, including older ones. Typsy provides **SCORM 1.2** and **SCORM 2004** packages. Use whichever version your LMS recommends.

A Typsy SCORM package is small. It doesn't contain the videos themselves: it plays the content from Typsy, so your learners always see the latest version of it.

### Setting up SCORM
1. **Contact us** to set up SCORM for your account. A SCORM key cannot be used for LTI.
2. **Sign in to the Typsy SCORM site** at https://scorm.typsy.com as your account administrator.
3. **Open Documentation** for step-by-step instructions.
4. **Find the content** on the **Courses** or **Lessons** pages. Each course and lesson page lists the content in each of the [formats](#formats) available for it, with **SCORM 1.2** and **SCORM 2004** download buttons.
5. **Upload the package to your LMS** as a SCORM activity.

## Learner data
Typsy asks your LMS for as little learner data as possible.

- **SCORM:** your LMS passes only its own learner ID. No name or email is sent, and Typsy doesn't ask the learner for them.
- **LTI:** your LMS sends its learner ID, and LTI also sends the learner's name and email. Typsy identifies the learner by your LMS's learner ID.

What goes back to your LMS is described in [What is sent back to your LMS](#what-is-sent-back-to-your-lms).

## Comparing LTI and SCORM
| | LTI | SCORM |
|---|---|---|
| Adding content | Content selector (Moodle and Canvas) or launch URLs | Download a package for each piece of content and upload it |
| Content updates | Always the latest | Always the latest |
| Result sent to your LMS | Score to the gradebook | Completion, score and time spent |
| Learner data sent to Typsy | LMS learner ID, name and email | LMS learner ID only |
| Versions | LTI 1.1 | SCORM 1.2 and SCORM 2004 |
