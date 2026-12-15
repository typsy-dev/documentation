# Integrating with Typsy
There are a variety of options to integrate with Typsy and sometimes the choices can be a bit confusing. The good news is that the process is typically simple and quick and we are here to help make it happen.

### Choose integration approach
You connect via either:
1. Learning Tools Interoperability (LTI)
2. SCORM
3. Typsy LMS API
4. [xApi](https://github.com/typsy-dev/documentation/blob/master/xApi.md) - contact us for more information about this feature.

Each of these approaches are detailed below under 'Integration options'.

### Integration overview
Any integration with Typsy requires that you support three key functions:
1. Member account management - how you create accounts for your users in the Typsy system (even if they never leave your learning management system they need an account in Typsy)
2. Signing into Typsy - how your members/users/staff will sign into the Typsy Platform (all users have the option of accessing Typsy directly to discover all the Typsy content and view their profile/certificates/badges )
3. Accessing Typsy content/training - how your members/users/staff will access our library of content (e.g. through an LMS or directly in Typsy platform) and the (optional) training assigned to them.

All of the integration approaches enable you to complete the aforementioned three key functions.

# Integration options
The following sections detail the specific integration options covered in the 'Integration Overview'. 

## LTI
Utilizing the Learning Tools Interoperability (LTI) standard is a common, robust and simple approach supported by many Learning Management Systems (LMS).

Typsy supports **LTI 1.1**. LTI 1.3 (LTI Advantage) is not currently supported. If your LMS offers both, choose LTI 1.1.

### What you get
- Typsy courses, lessons, videos and quizzes added as activities in your LMS
- Learners launch straight into Typsy content from your LMS. 
- Scores are sent back to your LMS gradebook
- In Moodle and Canvas, you can pick Typsy content from inside your LMS using the Typsy content selector

### Setting up LTI
1. **Contact us** with the name of your LMS and its web address(es), e.g. `yourcompany.lms-example.com`. We will set up an LTI key for your account. Each LTI key is for one LMS, and a SCORM key cannot be used for LTI.
2. **Sign in to the Typsy LTI site** at https://lti.typsy.com as your account administrator.
3. **Open Documentation.** It has step-by-step setup instructions for your LMS, already filled in with your account's launch URL, consumer key and shared secret.
4. **Follow the instructions in your LMS.** Then add Typsy content using the content selector in your LMS, or the launch URLs on the **Courses** and **Lessons** pages of the LTI site.

We recommend testing in a sandbox or test copy of your LMS first, if you have one.

### Supported LMSs
The LTI site currently has setup instructions for **Moodle** and **Canvas**. Typsy also works with other LMSs that support LTI 1.1, but each LMS has to be configured on our side first. If yours isn't one we already support, contact us and we'll add it.

## SCORM
Utilizing the SCORM standard is a common approach in many older Learning Management Systems.  Typsy always **recommends LTI over SCORM** as it is more feature rich.  As SCORM does not pass across the User's email address there are some additional steps in place, prior to watching the first lesson, to capture the email.  

Documentation on how to setup SCORM, using Moodle as an example - https://typsy.sharepoint.com/:w:/s/Development/EbHia077-NdNvDQqio16mSkBPgFFYCbHKCQueR9QOoSCWQ?e=JxtJOi
