This document will the contain the vision for classifieds-ui.com. The classifieds ui website will be a druid classifieds web app. The web app will be focused on giving users full flexibility to layout content as they choose free from the shackles of traditional forms. This will be achieved by using a slimmed down version initially of the below standalone editor.

https://uhf0kayrs4.execute-api.us-east-1.amazonaws.com/pages/create-panel-page

The Editor itself is part of the below project.

https://github.com/ng-druid/platform

The druid editor experience will be at the fore front of the publishing experience for ad creators.

Furthermore, the entire web app itself will be built using editor. Similar to how the explorer is created here the same can be achieved with ad content instead. The site could even go as far as to allow users to create their own pages like explorers for their own ad content specific to their ads for ad groups or all ads under one or multiple organizations. In theory separate mini sites could exist for each organization theme customized. However, I don't believe this will be in the initial MVP.

Code in classifieds-ui will be minimized to plugins specific to classifieds. Everything else will be generisized enough to be built into the druid Angular project. Most of which is probably already there unless we start getting picky.

The MVP will at minimum enable users to conduct the following activities:

1. publish ads
2. search ads
3. anonymous communication

# Panel Page as Ad

Ads will be created using a trimmed down version of the druid editor.

https://uhf0kayrs4.execute-api.us-east-1.amazonaws.com/pages/create-panel-page

There are some things that need to be done to achieve this on the editor side.

The first is be able to theme the editor differently easily. Different icon and replace gray with yellowish color would probably be enough for now. I imagine the site using a yellow and black type theme like in a classifieds book. That has always kind of been the plan. Although the current site on gitlab is styled much different using more space theme. So we could also go that direction as well. Either way need to be able to change the two main things easily without hacking platform obviously. It would also be good to monitor this for misuse and possibly enforce upload restriction limits for ads.

## Properties

* path: The path will be used as the category. Highly considering freeform since pre-render will automatically translate paths to s3 folder hierarchy.

## Content Type

### Snippet

usages
* Title
* Description
* Location (possibly)

Fields will be snippets slimmed down to text and markdown NOT html and script option. Either need to auto select and disable or completely hide disabled features in the editor. Need to determine how to disable certain features in a plugin. What is the best global strategy for druid to accomplish this with minimum fuse.

* hide content type select auto enforce markdown
* hide script textarea and span text textarea across space once occupied by script textarea.

### Media

usages:

* upload binary files
  * image
  * video
  * audio
  * pdf
  * etc.

Druid currently supports image uploads through the older golang rest vert-go api. That api is going away and being replaced with zero-trust signed urls. This allows direct communication fro the browser to cloud services with no middle layer required. Eliminates a server significantly reducing cost on multiple levels from infrastructure to developer time. This requires adding a crud plugin to support binary file uploads like images which would replace the verti-go api.

In the future druid will support video links like embedded youtube videos and actual video files. Possibly even 3d rendering. However, I don't consider these features part of the mvp.

# Search Ads

# Anonymous Communication