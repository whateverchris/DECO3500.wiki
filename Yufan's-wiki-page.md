# Promotional Material
## Poster
<img width="701" alt="截屏2022-10-19 23 26 48" src="https://user-images.githubusercontent.com/109893641/196973503-e169e5eb-8694-4db6-9040-ddc50de5bfef.png">

## Promotional powerpoint
[promotional powerpoint.pdf](https://github.com/whateverchris/DECO3500/files/9830968/promotional.powerpoint.pdf)

# Link to Prototype
The link below is to a prototype made with adobe xd. To use this prototype, you only need to open the link and interact with it by clicking.

https://xd.adobe.com/view/b98b162c-660a-4764-927e-9260a803441b-ecd8/

# Research
## Confirm topic
Our group's theme is disable accessibility, and I'm going to pick one area for research, which is accessibility for the blind. While browsing the Internet, I suddenly came up with a question that is how do blind people browse the Internet, and I decided to further investigate the Internet for blind people.

## Main investigation
In the beginning I looked up how blind people browse the web. Then I learned that in today's society, blind people use voice-over mode and screen readers to browse the web. I plan to study the operation process of the voiceover mode so I visited the instructions for using VoiceOver mode. [1] Blind people send instructions to the phone through gestures and voice control in voiceover mode, and read out the place pointed by the system cursor aloud through the phone, so that blind people know what they are browsing.

For this way of browsing the web, I began to think about some problems, such as how blind people can operate on some complicated interfaces through gestures. I started looking for information on blind people web browsing. During the process, I discovered a fact that I was not aware of before, not all blind people are completely invisible. [2] Many of them also possess a sense of light, which allows them to distinguish colors and shapes. Therefore, some low-contrast colors will also become a factor that hinders the blind from surfing the Internet. Another material verifies my idea that blind people do encounter accessibility problems in the process of surfing the Internet. [3] It also mentioned some more situations, such as when blind people encounter picture information, voiceover mode cannot help blind people understand the meaning of pictures.

I would like to know what some real blind people think, so that I can understand if there is a need for blind people to solve this problem. According to a study, 32 blind people participated in the survey, tested on 16 different websites, and the results showed that only 5.4% of the websites were accessible to the blind. [4] At the same time, it can be learned from an interview that the current screen readers also have certain defects. Users complain that due to imperfect functions, functions such as shopping cart and payment are hidden, which greatly affects the user experience. [5]

## Decisions after discover problem space
I have determined that my target users have needs in this regard. Above all, I hope to develop an app to solve the problems encountered by blind people in this regard. I decided to make an app for solving the problems while the blind surf the internet through voiceover mode. It enables blind users to browse the web with the simplest voice-over mode operation. 

# Requirements
## Problem define
After investigation, we can clearly know the problems that blind people are currently encountering online, which is the website has not completed the accessibility design for the blind. Those website have a complex layout or have a large number of pictures-based information with low contrast font color at all.

## Function requirement
So the first function that my app needs to have is to solve the layout problem of the website. My plan is that the app receives the information of the website through the url and converts it. Convert the layout to top-to-bottom. This makes it easier for blind users to read in VoiceOver mode. For problems caused by pictures, i can add a picture description to the uploaded picture through this app, so that blind users can understand the basic meaning of the picture.

At the same time, I also considered other problems that blind users may have when browsing the Internet. This type of convert function can be used not only for websites and pictures, but also for documents and videos. For documents, some complex layouts in documents also require the same solution as web pages, and should also be presented in a top-down manner after reordering. For videos, text descriptions can be added to the video content in the same way as pictures. In some specific cases, such as when the user is watching a video in a non-native language, a translation can be presented to the user.

After reordering documents and web pages, there is a function that can also greatly optimize the experience of blind people on this app. The text on the document or web page can be segmented, and each sentence has a blank line to reduce the workload of the voice-over mode and ensure the use experience of the blind.

At the same time, in this app, the user can join a forum. They can chat online after registering and choose to chat privately, or they can express their opinions in a public forum. This allows the blind to solve some previously unsolved problems in a social way, and at the same time enriches the social activities that the blind have few before.

# Design Process
## Persona for target user
<img width="504" alt="截屏2022-10-21 00 04 38" src="https://user-images.githubusercontent.com/109893641/197000628-ab3c08c9-afbe-4a58-9489-40b2d662ea47.png">

The above is the persona I made is my target user and i simulate a scenario mainly describes the use logic of the app. Mike is a blind student. One day he encountered a web page with a complicated layout when he was using the voiceover mode to surf the Internet. Then he used gesture operation to copy the top url and put it on the upload url interface in the app. Immediately, the app reorders the web layout, and Mike can then browse the web pages normally in voiceover mode.

## Low fidelity prototype and storyboard
![IMG_1457](https://user-images.githubusercontent.com/109893641/197003592-757eefd0-75d9-4988-8d80-14b83b1038ae.jpg)
![IMG_1458](https://user-images.githubusercontent.com/109893641/197003602-ae7edc4b-3c35-4eba-bc38-1da508cfc389.jpg)

The above are the low-fidelity prototypes and storyboards I made during the design process. The storyboards helped me clarify the flow of my app, and the low-fidelity prototypes helped me clarify what basic functions my app needs and how I plan to arrange them. In order to facilitate blind users to use my app, I hope to design the entire app in a top-to-bottom mode, and put a back button at the bottom of each interface for users to return to the previous layer. These ideas help me to make the final high fidelity prototype.

## High fidelity prototype
<img width="877" alt="截屏2022-10-21 00 47 10" src="https://user-images.githubusercontent.com/109893641/197009624-1fa44e5f-f5a9-49cc-a731-06917900e666.png">

Above is my final high-fidelity prototype with 24 screens in total. During the period, it was modified after several user tests through user feedback.

## User test feedback record
First test:
The user feedback is not very clear about the operation method of the app, and I hope to add some tips to help the user's operation.
Changes made:
The introduction function is added at the beginning, which is convenient for users to understand the specific function of each function and how to use it.

Second test:
User feedback said that the logic returned after upload is finally read is incorrect. Should go back to the re-upload interface instead of the confirmation upload interface.
changes made:
Modify the logic of back so that it is logical for users to re-upload after reading the content.

Third test:
Users have reported that there are left and right operations in the forum private chat option. Users are likely to accidentally touch the personalized signature on the friend information interface and then go all the way down, so that they cannot find where the avatar is and cannot enter the private chat.
changes made:
Close the interaction between the user and the friend's personal signature, only the avatar is set to be clickable, so as to maintain the overall style of the entire app from top to bottom.

Fourth test:
User feedback said that the small box on the login interface to keep the login interface cannot be unchecked after being checked.
changes made:
Add a prototype interface to make an unchecked interface to connect with the original checked interface.

# References
[1] Orange Guideline. “VoiceOver user guide” Orange Guideline
https://a11y-guidelines.orange.com/en/mobile/ios/voiceover/
(accessed n.d.).

[2] American foundation for the blind. “Screen readers” AFB
https://www.afb.org/blindness-and-low-vision/using-technology/assistive-technology-products/screen-readers
(accessed n.d.).

[3] Alex Zakharenkov. “How Do Blind People Use the Internet? Difficulties and Tools to Help Them Out” Pixelplex
https://pixelplex.io/blog/how-do-blind-people-use-the-internet/
(accessed Sept.2020).

[4] Christopher Power, André Pimenta Freire, Helen Petrie, David Swallow “Guidelines are Only Half of the Story: Accessibility Problems Encountered by Blind Users on the Web ”
https://www.firah.org/upload/notices3/2012/2207676-2207736.pdf
(accessed May.2012).

[5] nytime.“For Blind Internet Users, the Fix Can Be Worse Than the Flaws” nytimes
https://www.nytimes.com/2022/07/13/technology/ai-web-accessibility.html
(accessed Jul.2022).
