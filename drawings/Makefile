drawings = \
	joy_uuv_controller.png joy_arm_controller.png \
	ray_to_sonar.png nps_beam_classes.png beam_output.png \
	nps_beam_classes_v2.png \
	gpu_sonar_ray_theory.png gpu_ray_inheritance.png \
	ogre_basic.png

.SUFFIXES: .svg .pdf
.SUFFIXES: .svg .png
.SUFFIXES: .m   .svg

.m.svg:
	octave -q $<

.svg.pdf:
	inkscape --without-gui -D --export-pdf=$@ $<

.svg.png:
	inkscape --without-gui -D --export-png=$@ $<

all: $(drawings)

clean:
	rm -f *.pdf *.png

