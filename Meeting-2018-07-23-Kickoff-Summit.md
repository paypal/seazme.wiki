**Location**: Nike World Headquarters

**Attendance**: Silona Bonewald, Loren Sanz, Russ Rutledge, Noah Cawley

**Agenda/Notes**
---
What is needed from code search?
* Help with tax problem
* To find users/partners
* To find shared (inner source) projects

Define how collaboration happens on SeazMe
* On-boarding other new people ([Getting Started](https://github.com/paypal/seazme/wiki/Getting-Started))
* How are trusted committers chosen/managed ([How to become a TC](https://github.com/paypal/seazme/wiki/How-to-become-a-TC)).

Prioritize documentation to do.
* What is SeazMe? Why is it important?
  * Silona to write a wiki article base on the [AWS press release format](https://medium.com/bluesoft-labs/try-an-internal-press-release-before-starting-new-products-867703682934)
  * Outlined [here](What-is-the-SeazMe-Platform).
* How do I set it up?
  * Loren to document the steps in MD to get data hub set up.
  * Loren opened PR on [seazme](https://github.com/paypal/seazme/pull/5), [seazme-sources](https://github.com/paypal/seazme-sources/pull/1), and [seazme-hub](https://github.com/paypal/seazme-hub/pull/1).

Prioritize feature roadmap ([project board](https://github.com/paypal/seazme/projects/1)).
* Reflected externally.

Talks to submit to the Fall InnerSource summit
* Open sourcing your inner sourcing.

What models/approaches do we use to show data on the progression and success of inner source?
* Create a business model around inner source (w/ profit and loss in dev hours)
* Other possibilities for the model:
  * management hours
  * conversation hours
  * coding hours
  * documentation (reading (via search) / writing (via analytics))
* We expect that data hub and its analytics will help us to populate such a model.
  * This is a high-end use case.
* Here is an example of [an approach](https://github.com/paypal/InnerSourcePatterns/pull/87) to creating a data-driven model.
* The weights in the model can also be populated by survey data, or better yet build in such feedback mechanisms into your tools and experiences themselves.
* We want talking conversations to be directed toward documentation.  It's repeatable.
* Ideas and guidelines for a model around value for inner source:
  * Could the dreaded lines of code or numbers of pull requests be useful?  There may be a natural check against submitting intentionally bloated number of pull requests and lines of code since you have the embarrassment of trying to give that code to another team to maintain.  Not sure.
  * Could submitters have a reputation in the system?  Like Uber drivers who get rated after each ride the maintainers (e.g. trusted committers) could give a rating to inner source contributors.  Such a rating could serve as a check against intentionally bloated code or pull requests.
  * Could maintainers have a similar reputation in the system?
  * A reputation system could make a lot of sense if you view an inner source program in the role of a market maker, which we've seen play out before.  Many market makers in other fields have a trust and reputation system built in as one of the services that they provide that makes the market a viable place to do business.
  * Another source of metric is degree of inner sourcing that is happening.  When folks collaborate via inner source do they both report to the same manager, director, senior director, VP, C-level, etc.?  Theoretically collaborating with someone that is further apart in the org hierarchy is more difficult and also more valuable.

How does SeazMe relate to the Bitergia suite (ideal)?
* Silona doing a blog post about the challenges of measuring developer productivity accurately.
* There is utility in separating the raw data store (hub) from the _ElasticSearch_ used for views.
* Numerous points of synergy between the Bitergia and SeazMe suites that can be used together.
  * Collectors
  * End user views
  * Standalone modules (e.g. sorting hat).

What will happen with open sourcing the deployment scripts?
* Silona to talk to Andy
* One day it would be nice to have open-source sharable ways for deploying 
SeazMe (or portions of SeazMe) to Google Cloud, AWS, Azure.  IBM code-a-thon?

~Should we keep docs in MD file in the repo or in a wiki?~
  * Pros for MD file:
    * Can "comment" on a finished file by opening up a pull request against it with your comments/questions.
    * Anyone can propose changes, whether or not
  * Cons for MD file:
    * No sidebar feature that stays on the page no matter where you go in the document.
  * Going with wiki for now.