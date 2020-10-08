Welcome to the mTree wiki!

mTree is a suite of tools supporting computational experimental economics. It allows for both computational agent simulations along with human subject experiments all running simultaneously.

You can find detailed documentation at: http://mtree.readthedocs.io/en/latest/
[test](new page)
# Instructions for cloning the develop branch to your workstation to use as your mTree egg source
1. Clone the git repository locally
> git clone git@github.com:gmucsn/mTree.git
2. Checkout the develop branch from origin using:
> git checkout --track origin/develop
3. Install the current code folder as your egg (navigate into the git repo)
> pip install -e .
4. When you need to update your local copy, just navigate to the repository directory
> git pull