Writeup Project 5

- First test symlinktest passes with "open through symlink succeeded"
- Second test symlinkkTestv2 partially passes with "test_single_link: A points to target: PASS
test_two_link_chain: A points to B who points to target: FAIL (file contents not correct)"
This second FAIL is the answer to "what could possibly go wrong and the test that we need to pass"

To fix this second fail, I looked more into the if statement in sys_open: if((ip->type == T_SYMLINK)). I realised that if I wanted to change the A-->B-->target issue then I needed a loop. Therefore, I changed the if statement to a while loop.
This lead to me successfully solving all the tests in symlinkTestv2
symlinkTestv2
test_single_link: A points to target: PASS
test_two_link_chain: A points to B who points to target: PASS
test_long_chain: A->B->C->D->target PASS
test_dangling: A points to a file that does not exit: PASS
I was afraid of the condition where the files are linked in a circle. for example A-->B--A. This means that the while loop will never end as all of these file types are T_SYMLINK. I am not sure if this is the problem that the assignment is mentioning in "What else could go wrong". I do think this is a valid issue though and a potential problem.

I wrote a test for this in symlinkTestv2 called "test_circular_chain" which fails if the terminal appears to hang and passes otherwise. To solve the circular chain problem I could think of two solutions: 
1. Have a limit to the amount of symlinks that are chained together. This is the solution that I implemented and seems to have worked. In the event of a circular symlink that goes on forever, if there is a cap/limit that it reaches, it will be able to fail cleanly. I tried attempting this with having a links variable in the sys_open code and if the links are greater than 10 - ie there are more than 10 symlinks chained together, then it will exit. 
This solves the circular chain as it exits when the links reach 11. However, I can see this potentially failing in the event that someone has decided to (for some crazy reason) link 11 symlinks to each other. The program will exit out and not open the file.
2. This is a potential solution I was thinking of but did not implement. It would be to track the visited inode numbers so that if we encounter an inode that we have visited before, then we check our visited inodes list and recognize that it is a cycle, and then we exit. 
This would solve the problem mentioned in solution #1 where there will be no symlink chain limit.


I did not use AI to write any code for this project. I only used to initially to explain what each line does in sys_open but did not have a need to use any response that the AI generated in this report as it was only for my own understanding.
What I asked: "Can you help me understand this code line by line and simply (and then pasted sys_open)"
What came back: A line by line explanation of sys_open
What I checked or a result I changed: I read through the response and understood the function better. I did not change any result as this was only to help me understand what I was working with.