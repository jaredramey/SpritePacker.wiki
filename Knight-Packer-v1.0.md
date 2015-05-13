#How to Use Knight Packer:
1. Select you files
2. Hit "Preview Sprite Sheet" to create the sprite sheet and make sure it's correct
3. Once you're satisfied with the sprite sheet, hit "Create Sprite Sheet"
4. Create a new folder where you want to save the sheet
5. Name the Sprite sheet what you want and save
6. Another file browser will open that will be XML file save. Name it what you want and then Save

#Documentation:
Knight Packer GUI Design Spec:
![](https://cloud.githubusercontent.com/assets/8631571/7375948/eb30d3e2-ed90-11e4-9e54-b22fded275e6.PNG)
**Explanation Behind GUI:**
I created the GUI as it is in Knight Packer to try to balance the amount of information that the user has to deal with. When they're looking at the left side of the screen all they have to take in is the pictures that have been selected (item 1 in the picture above) and the buttons that they can use (Item 2 in the picture above). Then on the right side of the screen all they have to take in is the pictures they are previewing (Items 3 and 4 in the picture above)

#UML Class Diagram:
![](https://cloud.githubusercontent.com/assets/8631571/7381238/43307244-edb6-11e4-85b3-f3d5add50026.png)

#Data Structure:
![](https://cloud.githubusercontent.com/assets/8631571/7381234/40145652-edb6-11e4-8b1d-3e365adfbaeb.png)

#Data Algorithm:
![](https://cloud.githubusercontent.com/assets/8631571/7381232/3c391d88-edb6-11e4-832e-6217d806bda1.png)

#UML Documentation:  
![](https://cloud.githubusercontent.com/assets/8631571/7601477/7933c164-f8cb-11e4-865d-8607f87a9d32.PNG)

Explanation:  
Once the XMl file has saved; all the data from the sheet will be saved here. Everything is a child of <sprites> so that they are easily accessible. Id's are to make it easy for animation off the sprite sheet so you can look through them with an int. Height and width are also in here to make the data of the sprite easy to access and use.

#UI Testing:
_Started: 4/29/15_  
_Finished: N/A_ **(Failed)**

##Features to add in v2.0
-Delete Button (To remove images from image list)  
-Ability to move sprites in sprite sheet  
-Ability to Select multiple Files at once  
-Ability to choose final image type (.jpg/ .png/ ect.)