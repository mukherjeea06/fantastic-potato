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
I was/am afraid of the condition where the files are linked in a circle. for example A-->B--A. This means that the while loop will never end as all of these file types are T_SYMLINK. I am not sure if this is the problem that the assignment is mentioning in "What else could go wrong". I do think this is a valid issue though and a potential problem.