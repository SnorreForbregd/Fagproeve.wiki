A collection of articles for developers
# How the game works
## Engine
The game runs in Unity, and was developed using the 2022.3.7f1 LTS version
The code is written in C#
## Packages
The main packages used in this app are
* Unity's VR package
 * OpenXR Plugin
 * Oculus XR Plugin
* BNG VR Interaction Framework (PAID ASSET)
* TextMeshPro
* Unity's Engineering package

Other packages that I'm unsure if are used
* Timeline
* Unity UI
* Version Control
* Visual Scripting
## Code
I'll be honest, it's all just crammed into a single GameManager script, and I'm not quit sure how to explain it in a good way.

The code is littered with comments for everything though.

# How to contribute
The app was made modular, meaning it should be quite simple to add a new language or item.
## How to add a new language
1. Naming
 * For consistency and functionality, I'll use templates to indicate when names need to be exactly equal throughout the explanation
 * Templates will look like [LANGUAGE], [ITEM], etc.
2. Assets
 * You only need a single asset, a square flag PNG file of the country whose language you're adding.
 * The image should be named `Flag_[LANGUAGE]`
 * Import the image into the `Virtual Language/Resources/Icons/Flags`-folder
 * Right click the image, select `Properties`
 * Change the Texture Type from `Default` to `Sprite (2D and UI)`

![Image of the Flags folder in Unity, as well as the Properties tab of one of the flags](https://github.com/user-attachments/assets/cfb219f3-e2fb-47e0-8521-64b2a105a85c)

3. Enum
 * Next, go to the `Virtual Language/Scripts/GameManager.cs` script file, and go to Line 15
 * Here is the Language Enum
 * At the bottom of the Enum, add `[LANGUAGE],`

![Image of the code where the Enum is](https://github.com/user-attachments/assets/fa019f77-1100-4fcd-ac99-6e63cfb6aaa5)

4. Item names
 * After you've added your language to the Enum, go **3 lines below the `};` at the bottom of the Enum**
 * Here is the language list
 * At the bottom of list, add `// [LANGUAGE]`
 * Then, on the line below, add `new List<string>() {`, followed by the names of the objects **in the order and manner they appear in the lists above**, then ended with `},`
 * **THESE WILL BE THE NAMES DISPLAYED TO THE PLAYERS**

![Image of the code where the Language lists are](https://github.com/user-attachments/assets/48073608-5da0-4f6f-a5e2-58703def1839)
## How to add a new item
1. Naming
 * For consistency and functionality, I'll use templates to indicate when names need to be exactly equal throughout the explanation
 * Templates will look like [LANGUAGE], [ITEM], etc.
2. Assets
 * You only need a single asset per item, a square PNG file **with transparent background** of the item you want to add
 * The image should be named `[ENGLISH ITEM]`
 * The [ENGLISH ITEM] should be the name of the object in the English language
 * Import the image into the `Virtual Language/Resources`-folder
 * Right click the image, select `Properties`
 * Change the Texture Type from `Default` to `Sprite (2D and UI)`

![Image of the Resources folder in Unity, as well as the Properties tab of one of the items](https://github.com/user-attachments/assets/5afce5a4-1ae9-4292-b636-151f7e0699ff)

3. Language Lists
 * Next, go to the `Virtual Language/Scripts/GameManager.cs` script file, to Line 12
 * At Line 15, you should see an Enum
 * Go **3 lines below the `};` at the bottom of the Enum**
 * Here is the language lists
 * In **each of the lists**, just before the `},`, add `, "[ITEM]"` in the language specified in the comment above the list
 * This means that for the first list, which has the comment `English`, you add `, "[ENGLISH ITEM]"`

![Image of the code where the Language lists are](https://github.com/user-attachments/assets/48073608-5da0-4f6f-a5e2-58703def1839)