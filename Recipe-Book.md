* Install ncurses in fedora
  > dnf install ncurses-devel
* Enable temporary github access without password (one hour)
  > git config --global credential.helper 'cache --timeout=3600'
* The basic git cycle (not very elegant)
  * > git clone https://github.com/Open-SAI/gu-io.git
  * > git add *
  * > git commit -m "Note..." 
  * > git push