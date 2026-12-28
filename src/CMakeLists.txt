target_sources(dcamprof PUBLIC
argyllio.c
bisection.c
cJSON.c
colmath.c
dcamprof.c
dnglut.c
dngref.c
elog.c
gamut.c
glare.c
icclut.c
interp.c
jsonio.c
look.c
lut.c
lut3d.c
matopt.c
nmsimplex.c
observers.c
profio.c
spectraldb.c
spectraldb_cc24.c
spectraldb_kuopio_natural.c
spectraldb_munsell.c
spectrum.c
strbuf.c
target.c
tifio.c
tps.c
wcompat.c
xyz2spec.c
)

target_include_directories(dcamprof PRIVATE ".")

