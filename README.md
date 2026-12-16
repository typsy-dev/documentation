# Where you watch Typsy content
You can watch Typsy content in one of two places:

1. **[In the Typsy platform](#in-the-typsy-platform):** learners sign in to Typsy directly. They get the full Typsy library, their training, and their certificates and badges.
2. **[In your own LMS](#in-your-own-lms):** learners launch Typsy content from your Learning Management System (LMS) using LTI or SCORM, so your LMS stays their single platform.

Neither needs a custom integration. You only need an [integration](#integrations) to connect Typsy to your other systems, such as Single Sign On, your HR system or if your LMS has custom requirements.

## In the Typsy platform
Learners sign in to Typsy directly. You manage who has access in Typsy, or keep it in step with your own systems using the [integrations](#integrations) below.

To let learners sign in with your organisation's own login (e.g. Microsoft Entra ID), set up [Single Sign On (SSO)](SSO.md).

## In your own LMS
Learners launch Typsy content from your LMS, and their results are sent back to it. There are two ways to add Typsy content to your LMS.

### LTI
We recommend LTI (Learning Tools Interoperability) if your LMS supports LTI 1.1. You add Typsy content as activities in your LMS, and scores go to your LMS gradebook. In Moodle and Canvas you can pick Typsy content from inside your LMS.

See [LTI](Lms.md#lti).

### SCORM
SCORM works with most LMSs, including older ones. You download a SCORM 1.2 or SCORM 2004 package for each piece of content and upload it to your LMS. The only learner data your LMS passes to Typsy is its own learner ID.

See [SCORM](Lms.md#scorm).

### What you can add
You can add:
- courses
- lessons
- single videos, documents and SmartCards
- quizzes on their own

A lesson can be added with or without its quiz. See [What you can add to your LMS](Lms.md#what-you-can-add-to-your-lms).

## Integrations
You only need an integration when Typsy has to connect to your other systems. The usual ones are:

| Integration | What it does | Documentation |
|---|---|---|
| Single Sign On (SSO) | Learners sign in to the Typsy platform with your organisation's login | [SSO](SSO.md) |
| User management | Create, update and remove Typsy users from your own systems | [API V2](ApiV2.md) |
| HR system sync | Keep Typsy users in step with your HR system | Contact us |
| Content list | List Typsy courses and lessons in your own systems | [Content API](ContentApi.md) |
| Learning records (xApi) | Typsy pushes learner progress and completions to your LMS or reporting system | [xApi](xApi.md) |
| Custom requirements | An LMS with special requirements, or a custom extract or report | Contact us |

The [original API](Api.md) has been retired. Use [API V2](ApiV2.md) instead.

Contact us and we'll help you choose the right approach.
