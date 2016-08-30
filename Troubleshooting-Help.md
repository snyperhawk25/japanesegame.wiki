#_Sensei's Sentence Quiz Help_

I really do not have very much in the way of Troubleshooting or Help. However, here are the most important things:

##_Writing the 'customGameLevels.txt' File_

This is an example of the general formatting of the file, for future reference:

>
- **0008**
- **This is the question being asked?**
- **First Answer**
- **Second Answer**
- **Third Answer**
- **Fourth Answer**
- **1**
- **Medium**
>

1. This is the Question ID Number. It is a unique number used to identify the question if students see a problem with it.
2. This is the Question Text. This is where the actual question should go.
3. This is the Answer 1 Text. This is where Answer A should go. Try to keep it under 15 characters.
4. This is the Answer 2 Text. This is where Answer B should go. Try to keep it under 15 characters.
5. This is the Answer 3 Text. This is where Answer C should go. Try to keep it under 15 characters.
6. This is the Answer 4 Text. This is where Answer D should go. Try to keep it under 15 characters.
7. This is the Correct Answer Number. This should be the Number of the correct answer, where the numbers 1 through 4 correspond to the first fourth answers, respectively. (i.e: '1 = 'A', '2' = 'B', '3' = 'C', and '4' = 'D').
8. This is an unimplemented feature. Just write either "Easy", "Medium", or "Hard". **Don't forget this!**

Some other important things to mention about creating the file:

- The name of the file **MUST** be **'customGameLevels'**, and it **MUST be a text (.txt) file**.
- Do not leave any extra newlines or space characters at the beginning or end of the file, or between each question.
- Do not write the question number in the question text area. (Ex. Do not write "Question 1 Is this the question?" )


##_Uploading a new 'customGameLevels.txt' File_
1. Once into App42, click on **Storage** is the left tab.
2. Click on the **File** menu on the left.
3. We want to delete the existing file first, so click on the **Blue Arrow under the Manage column**. Click **Delete** and confirm.
4. Click on **Upload File** button above.
5. Enter in the relevant information:

>
- File name: **"customGameLevels.txt"** (this must be character-exact).
- User Name: [This field is not needed].
- Type: **TXT** (by selecting it from the dropdown menu).
- Description: [Write something here. I would recommend the date, or what the new information in the file is].
>

Then, Drag (or Click) the file into the **Upload Box** and hit **Submit**.