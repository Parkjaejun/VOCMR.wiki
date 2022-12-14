# Crime Scene Visualizing through Holo-lens


## 1. Objective
The project aims to look at different aspects of the visualisations of crime scenes regards to Mixed Reality.

How investigators interact with visual and other digital information will form the basis of new tools which can develop effective communication and collaboration across the crime scene.


## 2. Technologies & Functions
* Scanning
* Scripting
* Sharing
* Anchoring

## Scanning
Scan the important evidences and uploaded to the web server

## Scripting
Reconstructing Scenario without coding

## Sharing
The reconstructed scene can be shared to multiple devices such as Holo-lens, phones, and tablets

## Anchoring
All the 3D models are placed in the real world position using Azure Anchor.

* Highlighting: 
<br> Highlight the evidence by highlighter, asterisk, arrow or outline.
<br> Collect important evidence and description
* Posting: 
<br> Augmentation of evidence such as bloodstains, trauma photos and footprints.
<br> Notes to augmented post-it
<br> Take post-it, upload them to the server. 
* Timeline:
<br> Check the criminal's movements in chronological order
<br> Run the animation of the situation when select a time (Like YouTube)

## 3. Advantages
1. **Overcome limits of time and space**
<br>For example, case happened in Jeju-Island can be analyzed and commanded from seoul without going to the crime scene.<br>
Through this, the crime scene can be preserved without being messed up, which is an important part in investigation.

2. **Efficiency of Delivery**
<br>Big crime cases such as murder needs a vast amount of people or can be transited to a higher level group. In this case, without a lot of people going to the crime scene, they can share the scene through holo lens via TV or tablets.

3. **Documentation of records**
<br>Most of the crimes are recorded as document files with pictures. These data can be saved as MR data which can be used and make development in scientific investigation


## 4. How to use
GUI를 통해서 명령어를 입력한다.
<br>Insert instruction through GUI

명령에는 오브젝트 생성, 제거, 애니메이션(이동,스케일,회전)이 있다
<br>There are 'create object', 'delete object', 'animation (move, rotate, scale)' in the instruction.

오브젝트 버튼을 누르면 오브젝트를 서버에서 받아와서 씬에 생성한다.
<br>If you press the object button, the object is downloaded from the server and created in the scene.

명령어는 텍스트 형식으로 버퍼가 쌓인다.
<br>Instructions are text form, which stacks buffer.

씬 저장 버튼을 통해서 누적된 텍스트 명령을 텍스트파일로 작성해서 서버에 저장한다.
<br>Through 'save scene' button, save stacked instructions as text file and save it to the server.

플레이 버튼을 통해서 서버에 지정된 명령어를 불러온다.
<br>Load instructions from server through 'play' button.

불러온 명령어를 split을 통해서 씬 단위로 나누어 저장한다.
<br>Split the loaded instrutions and save them to the appropriate scene.

Next 버튼을 누를 때마다 명령어를 하나씩 작동한다.
<br>The instructions are activated when the 'Next' button is pressed.
