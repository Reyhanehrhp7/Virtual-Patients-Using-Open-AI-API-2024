This directory consists of two folders.
The first folder "RES0001" is an example of 
the output after running the program.

It has 4 files which are described as follows.

1) RES0001.txt   (this is just a copy of the transcript file)
2) initial_prompt_RES0001.txt (this is a "filled in" template)
   Your job will be to "fill in" the template as in this example
   Try not to create any new "slots" in the template such as
   "Family History" but if you think that you need to add a slot
   that is fine but make sure you announce the "slot update" in
   SLACK. It needs to be approved by Reyhaneh.
3) d_RES0001.txt (this is just the transcript file with all of the patient
   responses deleted)
4) sim_log_RES0001.txt (this is the output of your interaction with CHATGPT)


STEP 1: Create a folder for each of the transcripts you have been assigned.
For the first week you will only be assigned two transcripts.

STEP 2: Read the transcripts (e.g., RES0001.txt) and then try to fill out
 "initial_prompt_RES0001.txt" based on the information in the assigned
transcript.

STEP 3: Copy the folder "ChatGPTInterviews" and its subfolders to your
Google Drive.

STEP 4: Go to the file "gptsim.ipynb" and click on it and hopefully it
will open in GOOGLE colab you will first be prompted for the transcript
name (i.e., the name of the folder such as "RES0001") and then it will ask
you to type one of the following 4 characters. Just choose either "Y" or "Q"

Y: Conversation is going well...lets keep going
Q: The doctor utterances don't make sense anymore so stop the conversation.

STEP 5: REview the transcript generated in "sim_log_RES0001.txt" and then
possibly modify "initial_prompt_RES0001.txt" to improve performance. Then
upload your modified version of "initial_prompt_RES0001.txt" to the folder
"RES0001" (overwriting the previous version) on your google drive and go to Step 4. 
If performance looks good and no modifications are required then QUIT.
