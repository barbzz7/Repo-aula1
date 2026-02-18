# Repo-aula1
AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~
## cd documents

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents
$ git clone https://github.com/barbzz7/Repo-aula1.git
Cloning into 'Repo-aula1'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents
$ cd Repo-aula1

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents/Repo-aula1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents/Repo-aula1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents/Repo-aula1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        MeuArquivo.txt

nothing added to commit but untracked files present (use "git add" to track)

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents/Repo-aula1 (main)
$ git add .

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents/Repo-aula1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   MeuArquivo.txt


AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents/Repo-aula1 (main)
$ git commit -m "Criado arquivo MeuArquivo"
[main 435bbab] Criado arquivo MeuArquivo
 1 file changed, 1 insertion(+)
 create mode 100644 MeuArquivo.txt

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents/Repo-aula1 (main)
$ git log
commit 435bbab84f7eb434596e61e0917f22cccba2aa9b (HEAD -> main)
Author: barbzz7 <erica101barbosa@gmail.com>
Date:   Wed Feb 18 14:18:22 2026 -0300

    Criado arquivo MeuArquivo

commit 0ee7e2865d62b9304b8ed9a9ababe7dccbbd77a1 (origin/main, origin/HEAD)
Author: Érica Barbosa <erica101barbosa@gmail.com>
Date:   Wed Feb 18 13:53:15 2026 -0300

    Initial commit

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents/Repo-aula1 (main)
$ git push origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 312 bytes | 312.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/barbzz7/Repo-aula1.git
   0ee7e28..435bbab  main -> main

AzureAD+ERICARODRIGUESBARBOS@SLE212047 MINGW64 ~/documents/Repo-aula1 (main)
$
