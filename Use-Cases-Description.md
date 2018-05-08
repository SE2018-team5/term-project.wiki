**1. Load file.**

>**1.1 Preconditions:**

    None.

>**1.2 Main Flow:**

    Right after the program is started, the main window with two edit panels is displayed. On each edit panel, when &quot;Load&quot; button is clicked, then the program should allow the user to choose a file in the file system.

>**1.3 Subflows:**

    None.

>**1.4 Alternative Flows:**

    None.

***

**2. Edit file.**

>**        2.1 Preconditions:**

    None.

>**2.2 Main Flow:**

    When user presses a &quot;Edit&quot; button, the program allow the user to edit the content that shown in the edit panel **[E1]**.

>**2.3 Subflows:**

    None.

>**2.4 Alternative Flows:**

    **[E1]** When user clicked &quot;Edit&quot; again, the program disallow the user to edit the content.


***

**3. Save file.**

> **3.1 Preconditions**

    Load must be completed to execute Save.

    Changes needed in loaded C code files.

> **3.2 Main Flow**

    After Load files, user can save changes to the file at anytime [S1].

> **3.3 Subflows**

    **[S1] &#39;**Save as **&#39; :** Browse window / Save files at any directory and name that user sets.

> **3.4 Alternative Flows**

     Save cannot executed before file loaded

***

**4. Compare two files.**

> **4.1 Predictions**

    Load must be completed to execute Compare

> **4.2 Main Flow**

    This system provides Compare function that compare the files in both editing windows to highlight different parts. After user clicks Compare button, it shows different parts line by line with highlighted background color [S1] in each edit window.

> **4.3 Subflows**

     **        [S1]** If the two parts are the same, it will be displayed in white background; If the two parts are different, it will be displayed in yellow background; If there is a space in the different part, it will be displayed in grey background.

> **4.4 Alternative Flows**

    Compare cannot executed before file loaded.

***

**5. Search same line.**

> **5.1 Preconditions**

    After loading two codes on the display, auto-alignment should be performed.

 > **5.2 Main Flow**

    Read the two aligned codes from beginning to end and compare each line.

  Compare lines and find the same line.

> **5.3 Subflows**

    None

> **5.4 Alternative Flows**

    If the compared lines are different, they are skipped.

***

**6. Search different line.**

> **6.1 Preconditions**

    It should do automatically alignments after loading two codes on the display.

> **6.2 Main Flow**

    It compares each line, reading the two aligned codes from top to bottom and look for different lines

> **6.3 Subflows**

    None

> **6.4 Alternative Flows**

    It skips if the compared lines are the same.

**7. Merge two files.**
  1. **a.** Copy to Right

 8.a **.** 1 Preconditions

 After comparing two codes, it makes the lines get colored if the lines are different.

8.a.2 Main Flow

 When the lines get colored, press &quot;Copy to Right&quot; button. the button works as copying the colored lines in the left panel to the colored lines in the right panel. when the user press the button one more time, the two colored lines in left and right make equal.

  8.a.3 Subflows

   None

  8.a.4 Alternative Flows

   there is nothing to happen if the two colored lines are equal.

1.
  1. **b.** Copy to Left

8.b **.** 1 Preconditions

 After comparing two codes, it makes the lines get colored if the lines are different.

8.b.2 Main Flow

 When the lines get colored, press &quot;Copy to Left&quot; button. the button works as copying the colored lines in the right panel to the colored lines in the left panel. when the user press the button one more time, the two colored lines in left and right make equal.

  8.b.3 Subflows

   None

  8.b.4 Alternative Flows

   there is nothing to happen if the two colored lines are equal.

***

**8. Browser**

> **9.1 Preconditions**

    Load File, Edit File, and Save File requests.


> **9.2 Main Flow**

    Browse to the directory path of the file and select the file.

**9.3 Subflows**

    None.

**9.4 Alternative Flows**

    None.
