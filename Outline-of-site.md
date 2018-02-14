# Outline of Site

## What is FreeHelpie about
Connecting people to allow them to help each other. This can be either for non-specialist skills to help out locally, or for more specialist mentoring / training type activities, which potentially could be done outside of home or by connecting online.

## What is the FreeHelpie site
FreeHelpie is a cutdown form of social network, the initial functionality includes:
* Ability to post ads to offer help or get help
* A flexible search facility for these ads (search by category of activity, skills required, locations, etc)
* Ability for users to private message (one-to-one) each other to respond to ads
* User profiles consisting of general info about users that is visible to other site members
* Capture of user contact details, which can be made visible if a pair of users both agree to share details

On the roadmap:
* Ability for users to review each other after making contact and helping each other
* Email notification of new ads matching user's criteria etc

## Example user stories
### Story 1 - Bob needs help with his garden
1. Bob joins site, fills out profile
2. Posts "help wanted" ad
3. Other users see Bob's ad and message Bob
4. Bob selects one or several of the users who messaged to share contact details with
5. These users also agree to share contact details, they see each other's details
6. Somebody helps Bob in person with his garden
### Story 2 - Jane would like to use her executive skills to help less privileged people
1. Jane joins site, fills out profile
2. Jane searches for ads that are "help wanted" ads with skills that she has (team management, mentoring, career development)
3. Jane finds ads for several users who she would like to offer help to and messages them
4. After some back and forth Jane offers to share contact details with one of these users, they accept
5. Jane and the other user contact each other outside of the site and arrange a regular one-to-one mentoring session on Skype

Note, both of these stories relate to "help wanted" ads, but equivalent stories are possible with "help offered" ads - i.e. Bob could have searched for "help offered" ads rather than / as well as posting his own ad; Jane could have posted a "help offered" ad rather than / as well as searching herself.

## Guiding principles for the dev work
FreeHelpie is not likely to have any full-time technical staff in the immediate future, so the site must require as little technical input as possible. Given that future dev work is likely to be done by volunteers with only small amounts of time available, any code / infra needs to be as easy to work with as possible. Given that FreeHelpie is an unproven idea there is only a limited budget for hosting and money should not be wasted where possible. This leads to the following guiding principles:
* Code must be well-tested, i.e. we expect unit tests, integration tests, and end-to-end tests (ensures somebody with less context can extend / fix the site with confidence)
* The technology choices should be as obvious and natural as possible - avoid square pegs in round holes at all costs (people don't need to figure out the context of decisions if they would have made the same decisions themselves, avoids unneeded complexity)
* The code should be well componentised and gold standard
* The site should auto-scale as much as possible (don't waste money on unused capacity)
* The site should run on cloud managed services as much as possible (no patching etc)
* The site should scale to a reasonable number of users without requiring further dev work (some small amount of manual intervention to e.g. turn up a capacity factor in a cloud service would be OK)
