## Fork한 Repository 업데이트

원본 repository를 remote repository로 추가한다.

> 1. $ git remote add upstream https://github.com/alps-jbnu/litmus-site.git

upstream repository가 제대로 되었는지 확인한다.
<Blockquote>

1. $git remote -v origin  
2. https://github.com/YOUR_USERNAME/litmus-site.git (fetch)  
3. https://github.com/YOUR_USERNAME/litmus-site.git (push)    
4. http://github.com/alps-jbnu/litmus-site.git (fecth)    
5. http://github.com/alps-jbnu/litmus-site.git (push)  
  
</Blockquote>

Git의 fetch 명령을 통해 upstream repository의 내용을 불러온다
<Blockquote>

1. $ git fetch upstream  
2. remote: Counting objects: 75, done.  
3. remote: Compressing objects: 100% (53/53), done.  
4. remote: Total 62 (delta 27), reused 44 (delta 9)  
5. Unpacking objects: 100% (62/62), done.  
6. From https://github.com/alps-jbnu/litmus-site  
7.  * [new branch]      master     -> upstream/master  

</Blockquote>

upstream repository 의 master branch (혹은 원하는 branch) 로부터 나의 local master branch 로 merge 한다.

<Blockquote>

1. $ git checkout master  
2. Switched to branch 'master'  
3. 
4. $ git merge upstream/master  
5. Updating a422352..5fdff0f  
6. Fast-forward  
7.  README                    |    9 -------  
8.  README.md                 |    7 ++++++  
9.  2 files changed, 7 insertions(+), 9 deletions(-)  
10.  delete mode 100644 README  
11.  create mode 100644 README.md  

</Blockquote>

마지막으로 remote repository에도 push 해주면 된다

> 1. $git push origin master