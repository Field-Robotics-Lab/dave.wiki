drawings = \
	joy_uuv_controller.png joy_arm_controller.png \
	ray_to_sonar.png nps_beam_classes.png beam_output.png \
	nps_beam_classes_v2.png \
	gpu_sonar_ray_theory.png gpu_ray_inheritance.png \
	ogre_basic.png \
	ray_angle.png ray_vs_raster_angle.png ray_math_steps.png \
	gpu_ray_raster.png gpu_ray_trace.png \
	gpu_ray_and_raster.png gpu_raster_alignment.png gpu_ray_code_stack.png \
	sonar_scan.png sonar_scan_settings.png sonar_scan_reflections.png \
	sonar_complexity_roadmap1.png sonar_complexity_roadmap2.png \
	sonar_complexity_roadmap3.png sonar_complexity_roadmap4.png \
	sonar_complexity_roadmap5.png \
	ogre_normals.png \
	sonar_python.png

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

