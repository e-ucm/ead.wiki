eAdventure Mockup
=================

The app
-------

  **eAdventure Mockup** is a stand-alone application for mobile devices running Android that allows quick development of simple games. These games can be seen as prototypes ("mockups") of the more complex versions that can be developed using the desktop-only **eAdventure Editor**. Both applications complement each other:

  - **eAdventure Mockup** is for mobile devices (Android), which are very well suited to quick capture of art assets (via the devices' camera and the use of painting) and scene-composition (using your fingers to place elements), and are great for showing your work to others to elicit comments. It has a reduced set of options, which makes for a cleaner, more intuitive interface. No programming background is required. Games created with **eAdventure Mockup** can be enhanced using **eAdventure Editor**, which can also be used to package them for other platforms.
  - **eAdventure Editor** is intended for desktop use, and has more powerful, flexible and complex user-interfaces that can take longer to learn. Programming experience, while not strictly necessary, allows easier development of larger, richer games. Games created with ** eAdventure Editor**  _can_ be played back on ** eAdventure Mockup**  (or packaged in a variety of formats, including as stand-alone Android apps), but they _cannot be modified_ using ** eAdventure Mockup** .

The interface
-------------

  eAdventure **games** are composed of **scenes** that link to each other, and which are somewhat similar to slides in programs such as MS PowerPoint, but much more interactive. Everything in a scene (images, drawings, text) can be animated and respond to user actions and the "state of the game", which is kept in its variables.

  The interface of **eAdventure Mockup** has 3 main views: one to manage and choose a **game** to edit or play, one to manage and choose **scenes** in the current game, and one to **edit a scene** in the game. You will spend most of the time editing scenes. When managing or editing scenes, you can also launch the game using the play button (<img width=20 src='https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/play80x80.png'/>). When playing the game, you can always go back to the previous view by using the back button (<img width=20 src='https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/back80x80.png'/>).

  **Managing games:**

|Button | Description  |
|-------|--------------|
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/new_project80x80.png)| Creates a new, empty game, with a single blank starting scene |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/settings80x80.png)| Toggle help dialogues and change eAdventure Mockup's language (used for all dialogues) here |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/reorderAZ80x80.png)| Sort the list of games alphabetically |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/reorderZA80x80.png)| Sort the list in reverse alphabetic order |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/search80x80.png)| _Hide_ all games that _do not_ contain the text that you write here |

  **Managing Scenes:**

|Button | Description  |
|-------|--------------|
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/play80x80.png)| Plays the game from the start |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/share80x80.png)| Shares the game with whoever you choose, using your preferred method (mail, bluetooth, ...) |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/new_scene80x80.png)| Creates a new, blank scene for your game |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/settings80x80.png)| Toggle help dialogues and change eAdventure Mockup's language (used for all dialogues) here |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/reorderAZ80x80.png)| Sort the list of scenes alphabetically |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/reorderZA80x80.png)| Sort the list in reverse alphabetic order |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/search80x80.png)| _Hide_ all scenes that _do not_ contain the text that you write here |

  **Editing a scene:**

  There are 3 main areas within the scene-editing interface: 

   - the bar on the **top** (which you may need to _scroll_ sideways on small screen) contains buttons that apply to the _whole scene or game_, regardless of what is currently selected. 
   - the bar on the **left** (which you may need to _scroll_ vertically on small screen) contains buttons that only apply to the _currently-selected element_, which can be an image, a drawing, or text, among others. Touch any element to select it.
   - finally, the big (initially blank) canvas is your scene, where you place the elements that make up the game. When you select an element (for example, an image or a drawing), a small **context dialogue** pops up next to it, with buttons that apply only to the element that you have selected. 

<h4>Top menu (no selection required)</h4>

|Button | Description  |
|-------|--------------|
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/play80x80.png)| Plays the game from the start |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/share80x80.png)| Shares the game with whoever you choose, using your preferred method (mail, bluetooth, ...) |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/undo80x80.png)| Undoes the last action (almost any change is an action; for example, adding an element or modifying an element) |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/redo80x80.png)| Redoes the last action that was undone |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/paste80x80.png)| Pastes a copy of the last element that was copied (<img width="20" href="https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/clone80x80.png"/>, from the element context dialogue) |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/repository80x80.png)| Opens a dialogue so you can add free art elements from repositories in the internet. _You will need network access to use this feature_. Click on images to add them, or press <img width="20" src="https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/info80x80.png"/> to display more information about them. |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/android_gallery80x80.png)| Adds an existing image from the memory of your Android device |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/camera80x80.png)| Takes a photo and adds it to the scene |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/paint80x80.png) | Add a free-form drawing to this scene. You can draw using your finger, using different colors (<img width="20" src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/colorpicker80x80.png"/>) and line-widths, and also erase (<img width="20" src="https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/rubber80x80.png"/>) parts of the drawing until you consider it finished. |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/text80x80.png)| Add some text to the scene. You can later change what it says, how big it appears, and its color (<img width="20" src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/colorpicker80x80.png"/>). |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/interactive80x80.png)| Adds a square, transparent area that, when touched, can do things (in combination with <img width="20" src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/gateway_reverse80x80.png"/>, <img width="20" src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/variable80x80.png"/>, <img width="20" src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/sound80x80.png"/>, and <img width="20" src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/conversation80x80.png"/>).
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/gateway80x80.png)| Adds a door that, when touched during play, switches to another scene. The other, new, scene starts with a door that goes back to this scene. |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/others80x80.png)| Change the name of the scene, or make it the first scene in the game.

<h4>Left menu (selection required)</h4>

<table>
<tbody>
  <tr><th>Button</th><th>Description</td></tr>
  <tr>
    <td><img src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/gateway_reverse80x80.png"/></td>
    <td>Jump to the scene that you choose when the element is touched during play</td>
  </tr>
  <tr>
    <td><img src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/variable80x80.png"/></td>
    <td>Change game variables when the element is touched during play</td>
  </tr>
  <tr>
    <td><img src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/sound80x80.png"/></td>
    <td>Play a sound when the element is touched during play</td>
  </tr>
  <tr>
    <td><img src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/conversation80x80.png"/></td>
    <td>Add a dialogue speech bubble that will be shown when the current element is clicked. During play, the speech dialogue can be closed by touching anywhere on the screen. </td>
  </tr>
  <tr>
    <td><img src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/visibility80x80.png"/></td>
    <td>Show or hide the element during play, depending on the values of variables (<img size="20" href="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/variable80x80.png">)</td>
  </tr>
  <tr>
    <td><img src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/lock80x80.png"/></td>
    <td>Ignore touches during the game, depending on the values of variables (<img size="20" href="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/variable80x80.png">).</td>
  </tr>
  <tr>
    <td><img src="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/tween80x80.png"/></td>
    <td>Animate the element. The effects of the animations are only visible while the game is being played. Notice that all animations will repeat over and over again, and you can combine as many as you wish.
      <table width="100%">
      <tbody>
        <tr><th>Choice</th><th>Effect</th></tr>
        <tr>
          <td><img src="https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/rotate80x80.png"/></td>
          <td>Spins the element</td>
        </tr>
        <tr>
          <td><img src="https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/horizontal_move80x80.png"/></td>
          <td>Moves the element up and down</td>
        </tr>
        <tr>
          <td><img src="https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/vertical_move80x80.png"/></td>
          <td>Moves the element sideways</td>
        </tr>
        <tr>
          <td><img src="https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/decrease80x80.png"/></td>
          <td>Makes the element smaller and then normal</td>
        </tr>
        <tr>
          <td><img src="https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/increase80x80.png"/></td>
          <td>Makes the element bigger and then normal</td>
        </tr>
        <tr>
          <td><img src="https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-ldpi/images/blink80x80.png"/></td>
          <td>Fades the element in and out</td>
        </tr>
      </tbody>
      </table>      
    </td>
  </tr>
</tbody>
</table>

<h4>Context dialogue (next to currently-selected element)</h4>

|Button | Description  |
|-------|--------------|
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/toback80x80.png)| Moves the element in *front* of other overlapping elements |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/tofront80x80.png)| Moves the element *behind* other overlapping elements |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/clone80x80.png)| Copies the element. You can paste an exact copy into any scene using the paste button (<img width=20 href="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/paste80x80.png"/>)). | 
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/effects80x80.png)| Opens the element in a photo editor such as Pixlr Express, allowing you to replace it with an edited version |
| ![](https://github.com/e-ucm/ead/blob/master/assets-raw/skins-raw/mockup-hdpi/images/remove80x80.png)| Removes the element from the scene. Don't worry, you can undo (<img width=20 href="https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/undo80x80.png"/>) this |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/pencil80x80.png)| Changes the text that appears in this element (only for text elements) |
| ![](https://github.com/e-ucm/ead/blob/gh-pages/images/buttons/colorpicker80x80.png)| pens up a color-picker, allowing you to interactively change the color of the selected text (only for text elements) |
