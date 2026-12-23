# HiruOS

ROM para o Galaxy S20 FE (`r8q`), baseada na Evolution X 17 (branch `cnb`),
com central ColorOS + liquid glass, Dynamic Island e icones iOS em formato
Samsung.

**Desenvolvedores: Hirumisu e M**

## Source

So os repos alterados pela HiruOS ficam nesta org, como fork normal com
historico completo de commits. Todo o resto vem das origens
(Evolution-X / LineageOS / AOSP) pelo manifest.

```bash
repo init -u https://github.com/HiruOS/manifest -b main
mkdir -p .repo/local_manifests
cp local_manifests/r8q.xml .repo/local_manifests/   # ou baixe do repo manifest
repo sync -c -j$(nproc)
```

Build:

```bash
. build/envsetup.sh
lunch evolution_r8q-userdebug
m bacon
```

Notas:

- `vendor/gms` (GApps) nao e hospedado na org; vem da origem Evolution-X.
- Blobs Samsung vem do TheMuppets (`lineage-24.0`).
- Kernel 4.19 downstream + KernelSU.
