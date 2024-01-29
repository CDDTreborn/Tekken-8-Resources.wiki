Trial and Error Tree: 

Base: Using custom ue5, fmodel, blender

    A. Export from Fmodel

    Ba. Import to 3ds Max, use ActiveX Script, Export Settings:

![image](https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/3de90f01-fb5d-4c6b-8eb9-fa4499d07f0a)

    Bb. Import psk to Blender

        1a. Re-Orient Bones

            a. Scale to 100, Scene scale .01, Unit CM

            b. Export with UE Export settings, Uncheck deform only

            c. UE5 Import settings

            d. Reference SKT derived from SK_CH_empty_msl 

            e. RESULT: Non-mirrored bones look good. Mirrored bones look to have major bone roll issues.

        1b. Re-Orient Bones

            a. Scale to 100, Scene scale .01, Unit CM, Cleared Bone Roll

            b. Export with UE Export settings, Uncheck deform only

            c. UE5 Import settings

            d. Reference SKT derived from SK_CH_empty_msl 

            e. RESULT: All bones looked much worse than in previous attempts.

        1c. Import with 3ds Settings A

<img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/cf5ddd48-0912-4f2d-b700-19cddac4b449 width=50% height=50%>

        2. No Bone Orientation

            a. Scale to 100, Scene scale .01, Unit CM

            b. Export with UE Export settings, Uncheck deform only

            c. UE5 Import settings

            d. Reference SKT derived from SK_CH_empty_msl 

            e. RESULT: Mesh looked backward and much more distorted than previous attempts

    B. Import to Blender (psk) with Re-Orient Bones

    
    C. Import to Blender (psk) with No Re-Orient Bones




