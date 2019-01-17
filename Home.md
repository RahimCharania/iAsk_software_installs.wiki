Welcome to the iAsk_software_installs wiki!


# Building singularity containers

You need sudo access on any machine you want to build singularity images on:

Here is the general workflow:

$ sudo singularity build Sing_Image_Name.img Recipe.def

If you get errors for dependencies--> bets way to do it is just keep installing what dependencies are missing until you have a  successful running image i.e. it builds susccessfully

Now to test it you can either use  shell:

$ singularity shell Sing_Image_Name.img
> ##gives access to inside container

Now if you want to run a package/software on an image all you need to do is:

$ singularity exec Sing_Image_Name.img Package_Name

example:

$ singularity exec Sing_Image_R.img R

this launches R from the R singularity image Sing_Image_R.img

And so on. Easier way is to just alias the exec line to something easier so noob users don't need to know singularity jargon.



