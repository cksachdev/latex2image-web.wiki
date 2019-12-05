cd TEMP_DIR_NAME && exec docker run --memory=6g --rm -i --user="$(id -u):$(id -g)" --net=none -v "$PWD":/data "blang/latex:ubuntu" /bin/sh -c "timeout 5 latex -interaction nonstopmode -halt-on-error --no-shell-escape equation.tex && dvisvgm --no-fonts --scale=OUTPUT_SCALE --exact equation.dvi"

------------------------------------------------------------
latex - Converts .tex source file to .dvi intermediate
dvisvgm - Converts .dvi file to .svg vector image
svgexport - Converts .svg to .png or .jpg raster images
imagemin - Compresses .png and .jpg images

============================================================

Mactex is 4GB. Takes time to install:

Install Mactex:
brew tap caskroom/cask
brew cask install mactex

Restart laptop else commands will not work

export PATH=/usr/local/bin:${PATH} to ~/.bash_profile
source ~/.bash_profile


Docker commands:

Latex:
Converts .tex to .dvi (device independent) file format



timeout 5 latex -interaction nonstopmode -halt-on-error --no-shell-escape equation.tex


/usr/local/bin/texi2dvi --help

/usr/local/bin/texi2dvi equation.tex --output-format=dvi


DVISGM:

Converts .dvi to svg 


dvisvgm --no-fonts --scale=1 --exact equation.dvi


Convert .svg to .png

svgexport equation.svg image.png




For increasing the brightness :

\includegraphics[scale=0.75]

\includegraphics[width=50mm,scale=0.5]{method.eps}

https://tex.stackexchange.com/questions/66639/eps-figure-image-quality-loss-on-including-it-in-latex

For outputScale : 200%
93x24 pixel (instrinsic 109x28)

For outputScale : 100%
55x14 pixel


For decreasing the time : 

Bottleneck steps:
Step 1 tex to dvi- 
Step 3 svg to png- 








