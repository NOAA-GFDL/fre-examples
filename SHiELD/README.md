# SHiELD Compile Instructions
1. Ensure `fre_cli_version` is set as the correct module version loaded in the model YAML
2. Set `GFDL_GROUP` as the correct group ID in the model YAML

## Bare-metal build (Gaea c5)
```
module load fre/2026.02

fre make all -y SHiELD.yaml -p ncrc5.intel25 -t prod-openmp --execute
```

## Container build
During the SHiELD container build, if additional libraries are defined in the `container_addlibs` key in the compile YAML, one additional line to set up the spack environment inside the container is needed (in order for spack to find and load the libraries). For the selected container platform in the `platforms.yaml`, add this value to the `RUNenv` key:
```
RUNenv: [". /opt/spack/share/spack/setup-env.sh"]
```

Once that is done, follow the fre make step to build the model container:
```
module load fre/2026.02

fre make all -y SHiELD.yaml -p hpcme.intel25 -t prod-openmp --execute
```
