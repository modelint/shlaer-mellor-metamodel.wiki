_mint.sm-meta.system.tn.3 / Leon Starr / Version 0.1.0 in progress / 22-7-7_

Chapter eight of [\[MTC\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mtc-models-to-code-leon-starr-andrew-mangogna-stephen-mellor) examines bridging necessary to suppor the auto lubrication example. In this note we will re-examine some of that bridging in the context of our bridge subsystem work.

### Turning things on and off

In our Lubrication client domain we have an Injector class and we need to command the start and stop of injection for each injector via the Signal IO (SIO) service domain.

