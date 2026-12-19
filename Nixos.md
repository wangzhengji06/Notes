# Session with Dawn
## Session 1

### Nixos command

`nixos-rebuild repl` What this does is it is going to build the config.build.system.build.toplevel using the xxx as the configuration.nix. But actually you only get the derivation, you dont get the actual thing.

`nixos-rebuild build` will actually build everything, but still wont change the system.

`nixos-rebuild test` will do everything but not have an actual generation.

`NIXOS_CONFIG=xxx sudo -e` is a way to change inline what would be the configuration.nix used to repl, build, test, switch.

`sudo nix-channel --list`

### Nixos Good and Bad

What we want from Nixos is reproducibility. But Nixos by default does not give us that.

1. Configuration.nix is not an actual configuration.nix, it is just NixOS modules. In the implementation, what they just do is instantiate the configuration using configuration.nix. But still, you dont own the configuration itself. Module is like recipe, but not the ingredients.

2. Packages, modules and library are injected into the building process, and we dont like that because these parts are not reproducible.

3. It is related to reason 2, but all those modules, packages and library are coming from a git revision, which ultimately coming from channels. Channel can mutate.

### Flake

A flake is a special nix file that acts as the input locker that replaces the channels. It gives CLI to update the input and overwrite the cli. Another thing here is that it is the entry point for the project. The entry point will always be flake.nix.

But although flake is good for development, but it is not good for consumption. Nixos module should not force the user to use it using flake.

After defining everything, use flake.nix

### Git related

make use of `git add -p`

## Session 2

### Make the output of flake the instantiation of the configuration

cli can take any attrpath of the output of the flake. You can use whatever the form you like, but usually people like to do `nixosConiguration.hostname` because it is expected.

The result of the flake will be a `nixosConfiguration`.

flake by default uses pure mode. This means that, only the file that git is aware of can be copied into the nix store. So, only abosluate nix store path and relative path can be used.

`nix flake metadata` is a good command that can be used to check the flake.

There are different ways to fetch the nixpkgs, like tarball...

What does `flake=false` do? it means only fetching the input, while true would fectch the input and also evaluate its flake.

Inside `flake.lock`, the hash stands for the content that is fetched. When flake redownloads something, it needs to make sure the input is the same.

`nixos-rebuild build --flake .#golden` is used to build the system.

flake is pure, so cannot use something like `builtin.currentSystem` etc....

A good part about flake is you get the evaluation cache. You also control the source.

### Git worktree and bare repo

A bare repo means that you only get the .git file. Worktree is a seperate directory where one branch is checked out, while still sharing the same .git.
Here a useful alias is `clone --bare --config remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*`

### Nixos module system

The modules attr name, can accept function / attrset, or string like patterns. The reason why we directly pass the path string to module list is because, it allows to generate a key that is to avoid deduplicate the module import.

After I evaluate the configuration.nix, the NixOS module system loads it, calls it with module arguments like config, lib, and pkgs, and gets back a module attrset, I got to see that it returns a attrset. Then attrset is evaluated using the lib.evalModules.

It contains type, class, bascially telling you that "I am the configuration of nixos". config is the value of the options, it is also the result of evaluation. pkgs is the instance of the nix packages used here.

### Why is my build different than your build?

You should use `https://releases.nixos.org/nixos/unstable/.../nixexprs.tar.xz` as a fact that tarball is very explicitly just the Nixpkgs source tree. This will give you teh same source as the nix way of building the system

## Session 3

Why should you use nixos-rebuild build/boot? Because you technically cannot really switch a running kernel.

Question: I am only updating the nixpkgs by a small version, why does it download 4GB of data?

Answer: it is all the renewed build recipe,(like commit etc, not really derivation though) when you are doing flake uipdate, and nix does not patch your system. it is more likely completely copy something into the nixstore.

`nh os test .#golden` build and acitvate the new configuration

What does <pkgs> refer to? it refers to `nixosConfiguration.host.pkgs`. Also, `nixosConfiguration.host.config.nixpkgs.pkgs` is supposed to be an empty attribute set unless we provide one.

Strage thing we met, command not found is not available. THe reason is that we are using a very new channel that is not a release branch.

`nh os build-vm -r .` will be my new friend everytime I made change to the config.

One thing about the vm, it sets a weird default password.

```nix
virtualisation.vmVariant = {
	users.users.lzabry.initialPassword="";
};
```

`inherit (person) name age;` is equla to `name = person.name; age = person.age;`

## Session 4

### Options and Config

Check the home-manager/modules/nushell.nix. It will show you the module can declare options and provide config as the value.

### Homemanager

Nixos and homemanager does not share the same modules. Home manager has more user-related programs.

It is more convenient to use homemanager in a NixOS module instead of using the `evalxxx`, if you are on nixos.

The homemanager import the nixos module which injects the `homemanager.users` options, and we can provide the value for that option.

We are basically providing a a Home Manager module function.

In the configuration.nix, I need to refer to a package I enabled in home manager. I can use `config.home-manager.users.lzabry.programs.nushell.package`;

### Git Workflow

After creating a new file using `git add -N`, you can view change `git diff`.

But suppose that you want to stash those changes, what to do? `git reset` unstage files but kept the change.

Then you can do your `git stash push -u`. this will allow you to stash the newly added file also.

You can use `git clean -i` to remove stuff also.

`git stash push -p` what hunk should go inside. This is really good before you are trying to make commit.

`git commit --amend -m "qemu virtio-vga-gl"` allows us to change the last commit message and recommit

`git restore -p` allow you to choose what hunk to recover.

Confusing parts:
The beginning is that we met an error in home.nix but we do not have diagnostic inline.
So we modified the nixvim.nix to make it has that function.
Then,

1. I did nh os test using the new nixvim config.
2. We accidentally? git stash pop everything, which inlcudes home.nix as well as configuration.nix.
3. So we use git stash push -p and restash the neovim. Then we actually test to see how neovim is working after the nixvim config change.
4. It actually works, but teh weird thing is some count number is not rendered. so we use git stash push -u
5. Then we do a git stash list, and pop the stash at 1. And check the neovim config again.
6. We decide to give up and think this version is good enough. We do git add . and commit.

### The most tricky part -> make nixvim a standalone flake output

I want `packages.x86_64-linux.pug` to be a package. And since I am directly defining it as `(import ./nixvim.nix inputs).config.build.package`, then `nixvim.nix` 's output is just the built package.

Very confusingly, I need to somehow include the nixvim package in my user home right? I can add to packages as `inputs.self.packages.x86_64-linux.pug`. What is going on here? flake exposes the output through `inputs.self`, here the flake.nix already uses inputs, so configuration.nix also has inputs.

We dont want the imported things as a binding, we want a direct built packages using `evalNixvim`

### Others

Currently I have met Nixos Module, Nixvim Module, Homemanager module would also be a different kind of module.
They all use wrapper of lib.evalModules, using something like `evalNixos`, `evalNixvim` etc..

There are two kinds of fetchers. `builtins.fetchTarball` will return a nixstore path that contains the source file. On the other hand, `fetchfromGithub` will return a derivation.

Avoid build from derivation pattern: Something from a realization, occured during evaluation, is used again in that derivation. This is known as the inehrit from derivation pattern.

### Homeworks

1. Get familiar with the keybinding for daignostic
2. Understand why does count not work
3. Start a pull request for the home manager
4. Read the dedentric pattern.

## Session 5

### Dendritic Pattern

The idea of the dendritic pattern is that, there is a top-level configuration that insides of it, all other things are stored and organized.

What is a configuration? It is an application of the nixos module system. The objective is to store everything inside the top level configuration.

### What did I do

The first thing I do here is, I take the outputs part of the flake.nix, and I change it into something that I import that finally becomes flake output.

I then use `nix-shell --run nu -p nix-diff` to start a nix shell with nix-diff enabled inside it.

An important lesson, the flake output must be a synatically obvious function. So Dawn stopped me when I write it as `outputs = import ./outputs.nix`. Instead he insists of using `outputs = inputs: import ./outputs.nix inputs;`

Ok now I have a flake.nix that will have a output that use the above format. I then have an outputs.nix that inside takes input and return flake output for golden and pug.

Now I change my outputs.nix to return flake output again, but instead of manually importing golden.nix and pug.nix, I use makeFlake function. makeFlake option's second argument takes a flake-part module, so inside that i have to make golden and pug also flake-part module. We then convert golden and pug into flake-part module.

### Homework

1. Backup File
2. Install a font
3. Enable vi mode in nushell

## Sessoon 6

### Homemanager related stuff

`overwriteBackup` option will do is, suppose you have `kitty.conf` and `kitty.conf.backup`, then becasue of `backupFileExtension = "backup"`, if you install kitty using homemanager, then it will create a kitty.conf inplace, and rename your kitty.conf to kitty.conf.backup. The original kitty.conf.backup will be overwritten. This is an edge case that is supposed to be handled manually, so `overwriteBackup=true` should not be declared.

`useGlobalPkgs = true` allows you to use the same pkgs source as the nixos pkgs.

### Resolving the git conflict

git conflict involves 3 states. The change involves two states, the previous state and the change applied state. Another state is the currently conflicted state that is being applied to.
The idea is to let editor show all 3 states, then you can copy the part of the change applied state, and overwrite the whole conflict states,

After solving the git conflict, remember to use `git reset`.

`git stash show xx -p` to show the stashed thing

### Dendritic Pattern

How to tell a nix file is a flake part module:

1. it has inputs as argument
2. it has flake as a provided option
3. it is being imported using outputs.nix

We need inputs.self as `flake.output` so that we can call other define packages..

Some other good practices: config only pointes to the top level, for all the other config use @ features.

The philosphy is that, we want home.nix to become a flake-part module, but we still want nixos module importing another nixos module. How do we do that? The trick is to provide an option.

What we first did thought, is to refactor golden such that, it provides an option that will be evaluated to a deferred module. That module would go inside evalNixos, and we define that module using lib.mkMerge. I think it is very clean

### Homework

1. Look into Mergiraf
2. Look into carapace
3. Install nix-diff
4. Set up line number in neovim

## Session 7

### Setting the primary value

`lib.mkDefault` `lib.mkPriority` can set priority value. Default is actually a weak priority, while priority is the high priority.
We consider this question becasue when I try to use mergegiraf it enforces the diff3 merge style onto my config, so I use mkPriority zdiff3 to claim back without creating a conflict.

### deferredMdoule with apply

By making use of apply, I can create a wrapper module using apply that takes a module, and inject a key by using

```nix
apply = module: {
	key = "golden";
	imports = [module];
};
```

### Change home.nix to flake-part module

Not much thing to say, just make sure that the config is at the top level, and if you really need nixos module config, pass as a function

### auto-import

Mainly by making use of the improt-tree.

### Make name automatically computed

`options.nixos.configurations` defines a custom flake-parts option whose value is a lazily evaluated attribute set of named NixOS configurations.

`lib.types.lazyAttrsOf (...)` means that arbitrary keys such as `golden`, `laptop`, or `server` may exist under `nixos.configurations`, and each value must have the type specified inside it. That inner type is a `submodule`, meaning every entry such as `nixos.configurations.golden` is itself evaluated as a small module with its own options and module arguments.

Because the submodule comes from a named attribute set, the module system provides its attribute name through the `name` argument, so for `nixos.configurations.golden`, `name` is `"golden"`. Each submodule defines a single option called `module`, whose type is `lib.types.deferredModuleWith`.

A deferred module is module code that is stored now but is not evaluated by the current flake-parts module system; it will later be passed to the NixOS module system. `staticModules` automatically attaches an additional NixOS module to every value stored in this option, so each configuration receives `networking.hostName = lib.mkDefault name`; for `golden`, this effectively provides `networking.hostName = lib.mkDefault "golden"`, while still allowing the user to override it because `mkDefault` has low priority.

After all `nixos.configurations` definitions have been collected, `config.flake.nixosConfigurations` converts them into actual flake outputs. `lib.flip lib.mapAttrs config.nixos.configurations (...)` is equivalent to writing `lib.mapAttrs (...) config.nixos.configurations`: it iterates over every configuration while preserving its attribute name.

For each entry, the callback `name: { module }: ...` receives the configuration name and destructures its value to extract the deferred `module`. It then imports Nixpkgs' `nixos/lib/eval-config.nix` as `evalNixos` and evaluates that module using `evalNixos { system = null; modules = [ module ]; }`. The resulting evaluated NixOS systems are collected into an attribute set and assigned to `config.flake.nixosConfigurations`, meaning a declaration such as `nixos.configurations.golden.module = ...` is ultimately transformed into the normal flake output `nixosConfigurations.golden`.

### Homework

- Bind a key for code action
- Extract another flake-part module

## Session 8

### git related stuff

`git stash apply` vs `git stash pop`. The apply will keeps the change inside stash list. `git reset` is something you should do after `git stash apply`.

### Files vs modules

Files are topics. They are topics organizing the configs. Modules are things that we used to manage the improt relationship. For example, we want to import a bunch of settings for all the pc. That is like a moudle level stuff.

### lib.mkBefore lib.mkAfter

Very niche use case. I feel like it changes the import order.

### Homework

`nixpkgs.config.allowUnfree = true` What option is that? Survey
`environment.sessionVariable.NIXOS_OZONE_WL = "1"` Is this option still necessary?

## Session 9

### nix flake check

it is a command that is used to check whether the flake evaulates and run its tests.
A check is a derivation. if the derivation builds successfully, then the check is a success.
Check is organized in the form that, each system is an attrset of derivation.
A probable workflow is `nix flake update` and `nix flake check`, then you are know whether the derivation is built okay.

### nix's status in nixpkgs

nix has mutiple versions for download in nixpkgs. You have to tell what version you want to use. Check dawn's config for that.

### How do we provide the perSystem with the packages?

```nix
systems = ["x86_64-linux"];

perSystem = {pkgs, system,  ...}: {checks = {make = pkgs.gnumake;}; inherit system;};

```

Supposed that we manually provide the system. This is of course not good, because we wnat this to be autmoatically covered.
The above command does not work here, because flake-part by default use the input.nixpkgs. I use `flake=false`. This happens to have problem because the flake-part want legacyPackage.

Why does nixos configuration's pkgs instantiation work? Because in that case, it does its own instantiation, and in hardware.nix I define the system to be x86_64. But flake-part will not read something like that, it requires someone to expose that system info to it.

How do we solve this? We provide our own way of instantiation.

```nix
  perSystem = {system, ...}: {
    _module.args.pkgs = import inputs.nixpkgs {
      config = {};
      inherit system;
      overlays = [];
    };
  };
```

### How do we tell nix flake check what system of packages we want to build?

flake part can take systems variable.

```nix
systems = ["x86_64-linux"];
```

Then perSystem can take a module with system as the parameter, and use that list for the build.

But this is not good. Ideal way would be, we construct this list from extracting values from each nixos configuration.

### Homework

1. Search the hyprland related variable in nixos wiki
2. Consider dawn's alias for git clone
3. Get newest version of nix
4. Consider armilaria file navigation, picker, treesitter, syntax highlighting, which key, github cli gh(home manager programs gh)

## Session 10
### Pipe-operator
Pipe-operator basically change the order of applying function to variable in nix.
Nix uses function variable format. pipe use format like variable |> function. 


### How do we make it such that vm-variant has every user's password set as empty?
```nix
{lib, ...}: {
  nixos.modules.base = {
    virtualisation.vmVariant = {
      options.users.users = lib.mkOption {
        type = lib.types.attrsOf (lib.types.submodule {
          initialPassword = "";
        });
      };
      config = {
        virtualisation = {
          cores = 8;
          memorySize = 4096;
          qemu.options = ["-device virtio-balloon" "-vga none" "-display gtk,gl=on" "-monitor none" "-device virtio-vga-gl"];
        };
      };
    };
  };
}
```

Why does this work? 
Because nixos allows us to merge comptaible options. 
The only thing need to notice that this is declared as a normal priority. So if you want to overwrite it you need to use `lib.mkPriority`.

This option merging feature is not a nix language feature, it is more of nix module system feature that is achieved through `lib.evalModules`.

### Generate Files(readme/gitignore) in a flake project
```nix
{
  config,
  lib,
  ...
}: let
  cfg = config.git.ignore;
in {
  options.git.ignore = lib.mkOption {
    type = lib.types.listOf lib.types.str;
    apply = lib.naturalSort;
  };

  config = {
    perSystem.files.file.".gitignore".text = cfg |> lib.concatLines;
  };
}
```

This file declares git.ignore as an option of type list of strings, and provide the config for perSystem.files.file.".gitignore".text. This config is provided by the options declared in perSystem.files.file.

```nix
{
  inputs,
  config,
  lib,
  ...
}: {
  imports = ["${inputs.files}/flake-module.nix"];
  systems =
    lib.flip lib.mapAttrsToList config.nixos.configurations
    (name: {configuration, ...}: configuration.pkgs.stdenv.hostPlatform.system);

  perSystem = {system, ...}: {
    _module.args.pkgs = import inputs.nixpkgs {
      config = {};
      inherit system;
      overlays = [];
    };

    files.writer.app = true;
  };

  debug = true;
}
```
Why do we need `imports = ["${inputs.files}/flake-module.nix"];`? Because adding a flake to inputs does not automatically import its modules.

```nix
git.ignore = ["/result*"];
```
And you can declare the git ignore config elsewhere.


### nix flake check does not generate file for me, but after I create the file, nix flake check will help me update file
This is kind of puzzling me right now.

### Homework
1. Why does gh login fail to work?
2. Nixvim split
3. Read pure/impure nix
## Session 11
### The review for last time homework
When writing a flake-parts module, we should explicitly distinguish which lib and config we're referring to, since these names can also appear in NixOS and NixVim modules.
For pkgs, this is less of a concern because it isn't available as a module argument at the flake-parts top level. It's normally provided within perSystem

### Pure/Impure nix
Pure/Impure nix the article itself is by using a trick that, if we do not actually rely on the content of the fetched input, we can evaluate it under the pure mode by replacing the output with some predetermined magic string.

There are two main types of fetchers in Nix: evaluation-time fetchers, such as builtins.fetchGit, and build-time fetchers, such as pkgs.fetchFromGitHub.

Normal sandboxed builds cannot access the network. However, fixed-output derivations are an exception: they can download resources as long as their output matches a predefined hash. Actually, `pkgs.fetchFromGitHub` is itself a fixed-output derivation (FOD).

If we don't know the hash, we can use a placeholder hash and obtain the correct one from the build error.

Flake inputs are also fetched before evaluating the flake outputs. This is necessary because the inputs may contain Nix expressions required during evaluation. Flakes maintain reproducibility by recording locked revisions and content hashes in flake.lock.

We actually create an experiment, by calling `builtin.fetchGit` and `pkgs.fetchFromGithub` we create same derivation store path, which shows that it is indeed content based. 

### Add check for pug and golden
Pug was simple
```nix
flake = {
...
checks.x86_64-linux.pug = 
	config.flake.packages.x86_64-linux.pug;
}
```

Nixos part is hard. I need to construct something like `flake.check.system = {golden = xxx; silver = xxx};`
The system is contained inside the configuration file of each system though, this order is hard for us to manipulate.


the solution is as follows:
```nix
config.nixos.configurations
|> lib.mapAttrsToList
(name: {configuration, ...}: {
  ${configuration.pkgs.stdenv.hostPlatform.system}."nixosConfiguration:${name}" =
    configuration.config.system.build.toplevel;
})
```

This code uses List to merge many machines' configuration under same x86_64-linux property.

### Nom 
Give beautiful tree view using `nom flake check`.
`abort-on-warn` allows the nixflake check to stop when it reaches a warnjing

### Define per system for pug
```nix
    perSystem = perSystemArgs @ {system, ...}: {
      packages.pug =
        (
          lib'.nixvim.evalNixvim {
            inherit system;
            modules = [config.pug.module];
          }
        ).config.build.package;
```

What we did here is simple, just change the flake to perSystem. 

### Homework
1. Consider repository/formatting.nix
2. Consider repository/linting.nix
3. Condier neovim treesitter-context, read nixvim doc by the way.

## Session 12
### Notes on previous homework
The importing of the nixfmt project actually also brings a nixfmt as a flake result. By default treefmt-nix will set the `formatter.<system>` attribute of the flake, used by the `nix fmt` command.

When starting with a new programming language, please make good use of the inspecttree. 

### Remove the hardcode x86_64
Originally,
```nix
  config = {
    nixos.modules.base = {
      users.users.lzabry = {
        packages = [
          config.flake.packages.x86_64-linux.pug
        ];
      };
    };
```
The problem here is I am using my result defined in perSystem, but I am hard coding the x86_64-linux part. 

After,
```nix
  config = {
    nixos.modules.base = {pkgs, ...}: {
      users.users.lzabry = {
        packages = [
          (withSystem pkgs.stdenv.system (perSystemArgs: perSystemArgs.config.packages.pug))
        ];
      };
    };
```

The withSystem is a function provided at the top level of flake-part modules. It takes two arguments. First it needs the system of the current nixos(After all it needs to select one system from perSystem). The second argument is just a function, that takes the configuration for that system and returns the pug package.

After the modification I can use `nom flake check --print-out-paths`. Then I do git stash and nom check again, and I can compare the deriviation result. 


### How many pkgs instantiaon do we have for infra repo?
Three. perSystem, nixos, pug.
First, do we need three instantiations? Are there any good reasons? Actually no. By making them using then same instantiation, we reduce the evaluation time, and we can have the same config for them (unfree software etc... also the same overaly).
How do we know that they are different instantiations? 

We need to get access to pug's pkgs. We know that, evalNixvim provides pkgs to its modules through _module.args.
We can access through debug, and declare a new option for it `options.pug.configuration`, so that we can access it through nix repl.
```nix
    perSystem = perSystemArgs @ {system, ...}: {
      options.pug.configuration = lib.mkOption {
        type = lib.types.attrs;
        readOnly = true;
        default = lib'.nixvim.evalNixvim {
          inherit system;
          modules = [config.pug.module];
        };
      };
      config = {
        packages.pug = perSystemArgs.config.pug.configuration.config.build.package;

        checks.pug =
          perSystemArgs.config.packages.pug;
      };
    };
```

Okay now we can access pkgs in nix repl. How do we acutally check whether they are the same or different instantiation?

```nix
xxx.pkgs = {
...
} // {_unique_id = "foo";};
```

Then in nix repl, we can do
```nix
debug.nixos.configurations.golden.configuration.pkgs._unique_id
```
and it is not there, as expected.

### Homework
Right now you have two formatters, the one inside neovim and the one that is used for multiple files. This inconsistency needs to be solved explicitly.
## Session 13
### How do we obtain the pkgs instance from perSystem in the nixvim?
We can just take the pkgs from the perSystemArgs because we define pug under perSystem. And after reading nixvim doc, we realize that we can use `nixpkgs.pkgs` to set the pkg.
So how does nixvim instantiate its own pkgs instance at the first place? By checking the default.nix and flake.nix, we realize that they simply use the flake lock's nixpkgs source to call that for pkgs instantiation.

### How do we set the pkgs for the nixos?
We use `withSystem` to obatian pkgs instance. THen we can use `nixpkgs.pkgs = `. And this will cause infinite recursion.
Systems depend on nixos configuration (systems). perSystem depends on systems. nixos configuration (pkgs) depend on perSystem. How do we solve this?
welp the systems do not have to rely on nixos configuration. Our strategy is to create nixos.configuration.name.hardware.system


### What about the nixpkgs defined in nixos?
You can check `NIX_PATH` environment variable. It will show you some values preset. The first one is a channel. We, however do not want channels. It is not controlled by us. It is done by 3 steps:
1. set a value for nix.nixPath 2. Use nix channel command to delete all channels 3. nix channel enable = false. Allt these are nixos module options.


### Homework
1. Nixvim formatter to be the same as project
2. Read the commit history for the nixvim pull request. (lib/overlay.nix)
3. Make sure to fix the infinite recursion problem.

##


## Session 14
### What if we want to specify what software we needed to use as free
We are using flake, so everything is evaluated in pure mode. We need to find a way to define unfree softwares we need. 
Notice here that we are provide a list of strings for options, this allows us to directly consume what is defined inside this list.

By saing `config.allowUnfreePackages = perSystemArgs.config.nixpkgs.config.allowUnfreePackages`, we can directly pass the config.

```nix
perSystem = perSystemArgs @ {system, ...}: {
    config = {
      _module.args.pkgs = import inputs.nixpkgs {
        inherit (perSystemArgs.config.nixpkgs) config;
        inherit system;
        overlays = [];
      };

      files.writer.app = true;
    };
    options.nixpkgs.config.allowUnfreePackages = lib.mkOption {
      type = lib.types.listOf lib.types.str;
	  default= [];
    };
```


Then you can provide unfree software by using the following.

```nix
perSystem.nixpkgs.config.allowUnfreePackages = ["google-chrome"];
```


But one thing here, did you notice that I set the default value for this option to be an empty list? Without providing this empty list, it won't throw error, because of nix's laziness.

### Pug provided via overlay
Currently we are providing pug as a flake output, which is a packages. This is an anti-pattern. Why? We do not have to provide pug as a seperate package set. We can actually add it to our pkgs. That way, it is automatically inlcuded for any path that pkgs is supposed to be passed. You can also make use of such `callPackage` pattern in the future.

We start from what it will end up looking like
```nix
packages.pug = pkgs.pug.config.build.package;
checks.pug = pkgs.pug.config.build.package;
```


Then the way of importing it into nixos system would be as follows
```nix
 users.users.lzabry = {
        packages = [
          pkgs.pug.config.build.package
        ];
```


Now we want to use the following to add pug into the pkgs. Notice here that we add another new option for perSystem. We make use overlay.

```nix
    perSystem = {pkgs, ...}: {
      nixpkgs.overlays = [
        (final: prev: {
          pug = lib'.nixvim.evalNixvim {
            modules = [
              {nixpkgs.pkgs = final;}
              config.pug.module
            ];
          };
        })
      ];
```

We go and declare the option for perSystem.nixpkgs.overlays
```nix
    options.nixpkgs = {
      config.allowUnfreePackages = lib.mkOption {
        type = lib.types.listOf lib.types.str;
        default = [];
      };
      overlays = lib.mkOption {
        type = lib.types.listOf (lib.mkOptionType {
          name = "nixpkgs-overlay";
          description = "nixpkgs overlay";
          check = lib.isFunction;
          merge = lib.mergeOneOption;
        });
        default = [];
      };
```

Also we define legacyPackages to just be pkgs. When you do something like `nix run .#xxx`, then the xxx is checking against `legacyPackage / apps / packages.` So we just make it pkgs, this make everything easier.
```nix
perSystem = perSystemArgs @ {
    system,
    pkgs,
    ...
  }: {
    config = {
      legacyPackages = pkgs;
      _module.args.pkgs = import inputs.nixpkgs {
        inherit (perSystemArgs.config.nixpkgs) config overlays;
        inherit system;

      };
```

### Homework
1. nixpkgs.nix line 17. Figure out what does that line do and consider whether I want it.
2. Set up goto definition lsp keymap.
3. jumping nix.
## Session 15
### The importing of nixpkgs.nix
This is a self-contained module. We are impoting nixpkgs.nix as a nixos module into a flake-part module. 

### Checking real diff without zdiff3
```bash
git diff --no-ext-diff
```

### WHy does sometimes pattern parameters work over the signle named pattern
```nix
extraArgs = mapAttrs
  (name: _: args.${name} or config._module.args.${name})
  (functionArgs f);

# Call your module function
f (args // extraArgs)
```

Notice that it uses functionArgs to determine which additional arguments to retrieve from config._module.args.
If you pass a singled named pattern, you will get nothing.

### Hyprland, Wayland, X3...
Wayland is a protocol, hyprland is an implementation. 

### Providing homemanager option

```nix
users.lzabry.home.gui = {

};
```

And sideway we touched a topic that, we want to find all the config that we use for home manager. Then we go inside nix repl and search for `debug.config.nixos.configurations.golden.configuration.graph`, and we use `nix eval .#<path>` and we can see the dependency graph. However, we cannot get the homemanager's dependency graph when we try to visit `debug.config.nixos.configuration.golden.configuration.config.home-manager.users.lzabry.graph`

### Submodule is not acutally a module
Submodule is used to create a nested module evaluation; you can say it is just used to define configuration.

### Homework
1. Review nixpkgs.nix as the module, and understand what it does.
2. Expore the jumping.nix keymap
## Session 16
### Creating home manager option
Acutally this session is focus on this.

Before:
```nix
nixos.modules.pc = {
  home-manager.users.lzabry = {pkgs, ...}: {
    home.packages = with pkgs; [
      nerd-fonts._0xproto
    ];
  };
```

After
```nix
users.lzabry.home.base = {pkgs, ...}: {
  home.packages = with pkgs; [
    nerd-fonts._0xproto
  ];
```

WHat we did here is we make everything we defined inside home manager, which is used in a nixos module, to a flake-part option.

How do we use this flake-part option?

```nix
{
  lib,
  config,
  ...
}: {
  options.users.lzabry.home.base = lib.mkOption {
    type = lib.types.deferredModule;
    apply = module: {
      key = "base";
      imports = [module];
    };
  };
  config.nixos.modules.base = {
    home-manager.users = lib.attrsets.mapAttrs (name: {home, ...}: home.base) config.users;
  };
}
```

What is happening here?  We use the defferedModule because this is going to be a home manager module. ALso notice that submodule is just a way of creating nexted option and config.

What we essentially want is `home-manager.users.lzabry = config.users.lzabry.home` inside our created nixos module. We uuse mapAttrs to avoid writing lzabry twice.

### Checking what homemanager options do I have
```nix
nix eval .#debug.config.nixos.configurations.golden.configuration.options.home-manager.users.valueMate.attrs.lzabry.configuration.graph --json | fx
```

Use this and you can expore the home manager option
### Homework
1. Check infra/modules/netowrking/pc.nix -> dhcpcd.wait="background"; WHat does it do?
2. Add fx
3. Consider replacing nix-output-monitor with rom
4. Consider the neivim file-management.nix
## Session 17
### File-Management
Pretty intuitive, check by yourself

### Hyprland explanation
We define the hyprland config as, each attribute maps to an `hl.<name>(..)`.

if it is something like `mod = {_var = "SUPER";}` , it actually means mod = "SUPER".

if We provide a name like `mod = {_var = "SUPER"; name = dom;}` then dom = "SUPER"

Do we need to define mod? Becuase we are already using nix to generate lua code, we can use syntax like let in etc. 

The reason why we declare mod as a home-manager option is because we want to reuse it everywhere.

We defined the option this way:
```nix
options.wayland.windowManager.hyprland.mod = lib.mkOption {
      type = lib.types.str;
      default = "SUPER";
    };
```

Then we make use of it
```nix
let
inherit (homeManagerArgs.config.wayland.windowManager.hyprland) mod;
in {
wayland.windowManager.hyprland = {
bind = lib.concatLists [
[{_args = ["${mod} + SHIFT + CTRL + q"]}]]
```


### A pattern to be remembered: hjkl
```nix
hjkl = mods: f:
        {
          h = "l";
          j = "d";
          k = "u";
          l = "r";
        }
        |> lib.mapAttrsToList (k: d: {
          _args = [
            "${mods} + ${k}"
            (f d)
          ];
        });
```

What this does is it auomate all the key definitions related to left down up right to hjkl.

For example,
```nix
(hjkl "${mod}" (d: lib.generators.mkLuaInline ''hl.plugin.hy3.move_focus("${d}")''))
```


### Hyrpland option explanation
difference between fullscreen vs maximized: maximized will not cover the panel, but full screen will cover the pannellls

### Long list of Problem met
1. We found out that in the past we provide the xdg configuration in nixos config. It automatically set the `hardware.graphics.enable=true`. This problem was solved by grok.
2. There is some problem with vm and home-manager. We solve it by using 
```nix
home-manager.useUserPackages = true;
```
and
```nix
environment.pathsToLink = ["/share/applications" "/share/xdg-desktop-portal"]; 这个nixosconfig
```
3. The kitty always cover the other terminal. by setting `remember_window_size = "no";`, we fixed the issue.
### Homework
1. Consider using bootvine, try with and without dhcpcd = 'background'
2. Set the default editor, check infra for reference
3. Replace nom with rom
4. Figure out how you end up with `hardware.graphics.enable = true`
5. Consider moving audio bluetooth and gpu into the hardware/io directory
6. Make this workspace tabz

## Session 18
### Why did we remove a package from environment.systemPackages?
Who actually runs the program? If I want every user to be able to run a command, `environment.systemPackages` makes sense. If a service is the only consumer, check its NixOS module first. The module can refer to the executable by its store path without putting it on everyone's PATH.

I had a similar question about Neovim. Making the executable available and choosing my default editor are two separate things. For example, if `nvim` is already on my PATH, I can set this in Home Manager:

```nix
home.sessionVariables.EDITOR = lib.getExe pkgs.pug.config.build.package;
```

How do I test it? Start a fresh login session and run `git commit` without `-m`. If Git opens a different editor, check `git var GIT_EDITOR` as Git can override my default.

### How do I keep my tabs when I split a window in hy3?
Think of it as a tree. Suppose I have two tabs A and B. I want A to stay as it is, and I want B and C side by side inside the second tab.

1. Create the two tabs first.
2. Focus B and make the split inside that tab. Open C there.
3. To add another tab at the same level as A, move focus up to the group containing B and C first.

If I change the layout of the outer group, I lose the tab layout. The question to ask before pressing the key is which node I am operating on.

### Should I put my monitor configuration in Nix?

I thought it depended on how often I change it. Dawn gave a better example. I might use the same laptop display for a year and then need to connect a projector five minutes before a talk. How quickly do I need to change it when that happens?

In our setup, Nix generates the Hyprland configuration which loads a local Lua file. I can edit the screen layout and scale in that file without rebuilding the system.

What happens on the first login if the file doesn't exist? Use `home.activation` to create it after `writeBoundary`. The important detail is to preserve my edits on subsequent activations. Here is a simplified example assuming the directory already exists:

```nix
home.activation.ensureMonitors = lib.hm.dag.entryAfter [ "writeBoundary" ] ''
  run touch "$HOME/.config/hypr/monitors.lua"
'';
```

The file name has to match the Lua module we load. Test both cases in a VM. Start without the file, activate, add a comment to the file and activate again. The comment should still be there.

### Why use NixOS Facter when I already have hardware-configuration.nix?
My original question was whether Facter scans my computer every time I rebuild. In our setup we run the tool once per machine, review the JSON report and commit it. We can regenerate it when the hardware changes.

The reason to do this became clearer when we talked about updating nixpkgs. Suppose the generator picked kernel module A for my device. If I commit that choice in `hardware-configuration.nix`, updating nixpkgs alone won't rewrite that line. If I keep the device information instead, an updated NixOS module can use the same report to choose B when support improves.

```nix
# Example with the report next to this Nix file
hardware.facter.reportPath = ./facter.json;
```

Why does a relative path work here? `./facter.json` is a Nix path resolved relative to the file containing the expression. Quoting it as `"./facter.json"` gives me a string instead.

This also explains why the generated hardware configuration cannot just be thrown away. I still have to account for the filesystems I created, swap and any machine-specific choices. For CPU microcode, we looked up the defaults in the modules before deciding whether an explicit setting was redundant.

### What belongs in facter.json?
- A built-in Bluetooth controller may be connected internally over USB. Removing every USB entry would lose useful information. Check the vendor and product IDs before deciding which device I am looking at.
- An external keyboard I happened to plug in while scanning is a poor description of the laptop itself. Review serial numbers and other identifying information before committing.
- The driver currently bound to a device can change with the kernel. Review fields such as `drivers` and `driver_modules` separately from the device identity. Check the diff and the resulting system before dropping anything.
One useful debugging trick from this session was to bisect the list of probes when the scanner failed. We narrowed it down to the mouse probe on this machine, then checked the remaining set again.

### How do I test a hardware migration?
1. Separate the storage changes from the Facter migration. If I only moved definitions, I expect the same result.
2. Use `nix-diff` to investigate changes in the system derivations. We saw `fprintd` and changes in the kernel module list. Look for actual additions and removals in a long diff where some entries may just have moved.
3. Try the VM first. It has its own virtual disks, so a successful VM boot cannot tell me whether my laptop will mount its real root filesystem.
4. We used `nh os boot .` to prepare the next boot, checked how to select the previous generation, then rebooted the laptop and reviewed the staged changes.

### Homework

1. Carry over from Session 17. Trace where `hardware.graphics.enable` becomes `true` on my machine. Find the actual definition and the option that triggered it.
2. Add brightness controls. Consider moving the display-related configuration into `displays.nix`.
3. Set up Tree-sitter code folding in Nixvim. Try folding one Bluetooth device in the JSON report without folding the whole list.
4. Review the Linux-specific fields in `facter.json`. Prepare a separate branch or diff for Dawn to review. Keep uncertain entries for discussion.
5. Think about the storage contract. If I create the partitions manually, what must exist before the NixOS configuration can use them? Sketch one example for the root filesystem and the EFI system partition. How will NixOS identify each one, which filesystem does it expect and where should it mount it?
# Session from Online Video

## Introudction

### Inject and Run

`nix run nixpkgs#hello` does just a simple run. For example, `nix run nixpkgs#ripgrep -- --version` here the first `--` is used purely as a seperator.

`nix shell nixpkgs#hello` create an actual shell session.

`nix-shell -p hello ripgrep` is a good way to include mutiple packages into one shell.

### Expose Systemwide bin

`nix profile` is a way to remove or add packages and expose them systemwise. For example, `nix profile list` will list all the current packages. `nix profile add nixpkgs#ripgrep` will add the ripgrep into the profile.

What nix profile does is, it will append all these bin files to ~/.nix-profile/bin/. You can of course remove it using `nix profile remove nixpkgs#ripgre`.

You can even use `nix profile rollback` if you did some unwanted changes. Why is this possible? Becuase nix stores all the generations in the `.local` folder, and each generation is just a symlink.

`nix profile upgrade --all` will update all the packages inside nix profile.

### Clean(pinned also)

`nix-collect-garbage` will automatically clean all the unpinned files in nixstore. However, for example, our nix-profiles still have a backup for all the previous versions. To install these files as well, use `nix-collect-garbage -d`.

## Nix as a language

`nix eval --json` allows you to render the nix version to json. File format like `json`, `yaml`, `toml` are all supported, so you can use nix as the template.

Now everything below assumes that you are typing insdie a nix repl.

`:doc builtins.throw` allow you to see the help command from nix on how to use this function.

`nix repl --file '<nixpkgs>'` eval Nix expression interactively against Nixpkgs.

`:u pkgs.hello` built it + give me a shell where I can use it.

`:b pkgs.hello` Build it.

`:p {x=1; inherit s;}` means print the value recursively.

`:r` to reset.

### attrset and inherit

`{}` works like a dictinoary in python

`{inherit x; inherit (s) a b; }` here it bascially means take the s.a and s.b into the a and b inside this attrset.

`set ? a` is a in the attrset?

`set.c or 10` is set.c there? if not give me 10.

You can think of currying in nix like Python's class.

`let` is good because after the let cluase ended it goes out of the scope.

`with` will overwrite the previous with, if two with in the same scope. But global one always wins.

Use two \`\` to start margical lines.

You can use `//` to do union. Union, just like with, will let the latter one wins.

`import file.nix` is just trying to evaluate the nix pression in file.nix.

There is no statement in nix, the whole file has to be one big expression.

### How to debug the nix

You can use `builtins.trace "hello!" (x+y+z)` to print some helpful information

`break` written inside nix will set a breakpoint, you can use `nix eval -f debug.nix --debugger` to stop at the break point, and use `:env` to check the variables, and use `:c` to continue.

### Lazy Evaluation

Nix ix doing lazy evaluation. Which means: it sometimes wont access the variable, if all it needs is to evaluate its length, or even no need for evaluation at all. o

### List

has `tail`, `head`, `length`.

Use `++` to conctenate list.

Plese always add space `x + 1`, because nix allows the name like `x-1` as a variable name.

### map, filter, foldl' and friends

`builtins.filter (x: x > 2) [ 100 2 30 ]` can be used to filter

`map (x: x * x) [ 1 2 3 4 5]` can be used to map

`foldl` just like reduce

### Way to import Nixpkgs

`pkgs = import ./path/to/nixpkgs {}` the nixpkgs actually return a function, thus it is required to provide an empty bracket, or some real arguments.

## Dev Shell

### The normal way: using nix-build and nix-shell

The problem with docker is that, first, it seperates the environment, also every time you want to make change you will have to rebuild docker.

Here is an example of shell.nix that you can define

```nix
let
  pkgs = import <nixpkgs> { };
in

pkgs.mkShell {
  packages = with pkgs; [
    byacc
    automake
    autoconf
    pkg-config
    gnumake
    ncurses
    libevent
  ];
}
```

You can use this to build tmux. What is better compared to docker is that, when you want to rebuld the tool using bison instead of byacc, you can just redownload package, and rebuild, But if you are using docker, then you will have to rebuild everything again.

Now you can smoothly transform from shell.nix to default.nix

```nix
let
  pkgs = import <nixpkgs> { };
in
pkgs.stdenv.mkDerivation {
  name = "tmux";
  src = ./.;

  nativeBuildInputs = with pkgs; [
    byacc
    automake
    autoconf
    pkg-config
  ];

  buildInputs = with pkgs; [
    ncurses
    libevent
  ];
  preConfigure = ''
    ./autogen.sh
  '';
}
```

`nativeBuildInputs` are all the commands that you really use during the build process.

And here is a even more beautiful thing, if you use `nix-shell`, and there is not `shell.nix`, it will actually read `default.nix`, and install all those nativeBuildInputs and buildInputs.

So now we both have a development shell and a production deployment method.

We can also write the following release.nix

```nix
let
  pkgs = import <nixpkgs> { };
  tmux = pkgs.stdenv.mkDerivation {
    name = "tmux";
    src = ./.;

    nativeBuildInputs = with pkgs; [
      byacc
      automake
      autoconf
      pkg-config
    ];

    buildInputs = with pkgs; [
      ncurses
      libevent
    ];
    preConfigure = ''
      ./autogen.sh
    '';
  };

in
{
  inherit tmux;
  devShell = pkgs.mkShell {
    packages = with pkgs; [
      shellcheck
      clang-analyzer
    ];
    inputsFrom = [ tmux ];
  };
}

```

Then we can use `nix-build release.nix -A tmux` to build the nix from the attribute set returned.

We can further define the shell.nix as the following

```nix
(import ./release.nix).devShell
```

And your default.nix can be

```nix
(import ./release.nix).tmux
```

We get the both of best worlds, we get a minium deployment way, and we can also have a development environment with tools installed.

### The flake way

Use `nix flake init` to initiate a directory, it will create `flake.nix` with tempaltes inside.

We can make use of the release.nix to do the magic trick

```nix
{
  description = "Cool tmux flake";

  inputs = {
    nixpkgs.url = "github:nixos/nixpkgs?ref=nixos-unstable";
  };

  outputs =
    { self, nixpkgs }:
    let
      pkgs = nixpkgs.legacyPackages.x86_64-linux;
    in
    {
      packages.x86_64-linux.default = pkgs.stdenv.mkDerivation {
        name = "tmux";
        src = ./.;

        nativeBuildInputs = with pkgs; [
          byacc
          automake
          autoconf
          pkg-config
        ];

        buildInputs = with pkgs; [
          ncurses
          libevent
        ];

        preConfigure = ''
          ./autogen.sh
        '';
      };
    };
}
```

Also by making use of `nix build -L` we can show the full log of what is being built.

Also use `nix flake show` to evaluate the flake, what will be built in the end?

Use `nix develop` to enter into the development shell defined by flake.

### direnv

Just use it....

## How Nix builds: sandbox -> derivation -> hash -> store

- Evaluations translate .nix expressions to .drv derivations
- A derivation is a machine-readable recipe without dynamic types
- A realized derivation results in a read-only output path with build products: /nix/store/<hash>-<packagename>

The hash for build products, unlike docker, describes the input.

### Inside the sandbox

Suppose we have builder.sh as the following

```bash
echo "hello there" > $out
```

And we have the default.sh as the following

```nix
let
  pkgs = import <nixpkgs> { };
in
derivation {
  name = "myDerivation";
  system = builtins.currentSystem;

  builder = "${pkgs.bash}/bin/bash";
  args = [ ./builder.sh ];

}
```

If you type `echo ${nix-build}` you will see the message "hello there", this should be expected.

`builtins.derivation` is the most fundemental function used to build drv. It has 4 parameters, name is just used as the name. system is just a tag of what this package is meant to be built on. builder here is spcified to bash because we need something to run the build command, and args can be a lot of commands to be executed inside the bash.

The whole build process happens inside a sandbox. If you want to specify any env, you can add it inside derivation.

Now look at this setup

```nix
let
  pkgs = import <nixpkgs> { };
in
derivation {
  name = "minimal-package";
  system = builtins.currentSystem;

  builder = "${pkgs.bash}/bin/bash";
  args = [ ./builder.sh ];

  COREUTILS = pkgs.coreutils;

}
```

```bash
declare -x

echo "we are in $PWD"
$COREUTILS/bin/ls -lsa

echo "hello there" > $out

```

What would happen is nix saw that you are using a drv inside the input, so it will build it and put it in the Nixstore. The whole coreutils will be realized.

It is not surprising that the `ls` basically prints nothing.

A better way of using ls is:

```nix
PATH = "${pkgs.coreutils}/bin";
```

To summarize, sandbox is basically purely detached from our environment, we cannot access any files or download from internet, we only have minimal POSIX environment.

Also a trick to add some tool inside sandbox is using the following

```nix
PATH = pkgs.lib.makeBinPath [
	pkgs.coreutils
	pkgs.curl
	pkgs.input
];
```

### What is derivation

`nix derivation show $(nix-instantiate  )` We can use this to showe that what drv is created.

Here the `nix-instantiate` means it only creates the drv, not build it fully.

### runtime dependencies

By checking `ldd ./bin/xxx` we can see that the binary depends on some run-time environment. So if we directly copy this to another server without the run time environment, it would fail.

`nix-store --query --tree $(nix-build)` allows you to check the run time dependencies

`nix-store --query --tree $(nix-instantiate)` allows you to check the compile time dependencies

When closing down the sandbox, nix evaluates the hash and the original hash, and understand what are run-time dependencies. so Nix builds a closure for that program.

You can also use `nix-tree` which bascially shows everything in a more clear way.

Another good command is `nix-diff` to check how two dependency trees are different.

To copy closure: `nix copy --to ssh://server $(nix-build ...)`

`nix why-depends ./result /nix/store/...-glibc-...` tells you why ./result depends on this dependency
[112;5u

### bad surprise

Make a src folder if you can, otherwise you might copy something you dont want into sandbox.

A trap is copying the result file into the sandbox, now you have different has and no cache everything you rebuild....

## Package software with stdenv.mkDerivation

`stdenv.mkDerivation` is built on top of `builtins.derivation`. This is the method that we usually acutally use...

Usually when you build an open source project from source, you first wget the tar.gz file, then you use tar xf to unzip it. Then you run `./configure`, `make`, `make test`, `make install` to install the software on your system.

```nix
let
  pkgs = import <nixpkgs> { };
in
pkgs.stdenv.mkDerivation {
  name = "hello";
  source = "./.";
}
```

### What is behind stdenv.mkDerivation

This whole process can be seen as magical, as we do not have gnumake, and if we dont archive it, it will still work, which means it automatically use `tar xf`.

The stdenv comes with the following dependencies by itself:

- Bash
- C compiler
- coreutils
- findutils
- diffutils, patch
- patchelf
- awk grep sed
- tar bzip2 gzip xz
- Make

And of course depencies are allowed to be inputed to mkDerivation

- nativeBuildInputs -> compile time deps
- buildInputs -> run time deps
- progagatedBuildInputs -> run time deps of scripts, useful for Python-like scripting language
- checkInputs -> test deps, you can drop them if you are aiming at cross compilation

Later this can be cross-compiled.

### stages

- dontUnpack
- dontPatch
- dontConfigure
- dontBuild
- doCheck
- dontIntall
- dontFixup
- doInstallCheck
- doDist

You can see that by default, Check stage, Install Check stage and Dist stage is disabled.

### Hands on

```nix
let
  pkgs = import <nixpkgs> { };
in
pkgs.stdenv.mkDerivation {
  name = "hello";
  src = ./hello-2.9.tar.gz;

  nativeBuildInptus = [
    pkgs.help2man
  ];

  patches = [
    ./my.patch
  ];

  configPhase = ''
    ./configure --prefix $out
  '';

  buildPhase = ''
    make
  '';

  doCheck = false;
  checkPhase = ''
    make check
  '';

  installPhase = ''
    make install
  '';
}
```

This shows a way I change the hello.c to print hello nixos, and I then can build from scratch this project.

What is exactly happening? So nix is actually doing a lot of bash shell scripting at the back and trying to detect whether some file exists in the project. If exists, it will try to run some command like `make` and `make install`.

### Debugging the Nix builds

`nix-build --keep-failed`: Will keep the env file and the source folder that might be damaged.

`nix-build --debug`: This will print a lot more information about what is being built.

`pkgs.breakpointHook` would freeze your drv, and let you attach to your sandbox.

`set -x` can be added to PreConfigure phase, this might be a more straightforward way.z

### Pinning nixpkgs

If you open the nix repl and toString the nixpkgs, you will find a folder on the os.

To make nix expressions build forever, it is possible to pin all the inputs.

nix supports output-address, like `fetchurl`, `fetchTarball`, inputs my varied, output is fixed, network allowed in the network.

There are some tools that allow you to do that too. `niv`, `npins`, `nixtamal`. Compared to `flake`, they may have other advantages.

Let's try nitamal.

```bash
nix-shell -p nix-tamal

nixtamal set-up #this step will fetch another tarball of source so it might take some
```

Now you can modify the default.nix using this

```nix
let
  sources = import ./nix/tamal { };
  pkgs = import sources.nixpkgs { };
```

### Fetching url

In the following instead of we providing the source code, we provide a link to fetch the tarball.

But something to be noticed here, first url can be a list, which means that you can add mirror.

Secondly, the nix only checks the hash to make sure it is the same directory, so if you dont change the has and just change the url, nix will choose not to connect to the Internet.

```nix
  name = "hello-2";
  src = pkgs.fetchurl {
    url = "https://gnu.mirror.constant.com/hello/hello-2.9.tar.gz";
    hash = "sha256-7Lt6IhQZbFf/k0CqcUWOFVmr049tjRaWZoRpNd8ZHqc=";
  };
```

There are many more fetches

`fetchzip` will auto unpack
`fetchpatch` will normalize patch
`fetchgipt` supports submodules

`nix-prefetch-git/url` will put something in the NixStore, and you can check the information, this is gery good for large downloads.

### Language-specific builders

Languge-specific builders are one level higher abstraction compared to stdenv.mkDerivation.

Just read the nixpkgs manual, I think you can find the necessary options, like `buildPythonPackage`, `buildPythonApplication`

### Build Helpers

Build Helpers are wrapper function around mkDerivation that are helpful for recurring tasks like the following

- Create a preconfigured nix shell
- Running simple scripts to generate package outputs
- Creating prepackages standalond script
- Creating text files
- Batch-Symlinking of scattered paths

`pkgs.mkShell`: Create a development shell

```nix
let
	pkgs = import <nixpkgs> {};
	myPython = pkgs.python313.withPackages (ps: with ps; [flask numpy requests]);
in
	pkgs.mkShell {
		packages = [
			myPython;
			pkgs.python312.pkgs.black
			pkgs.python314.pkgs.mypy
		];
	}
```

`pkgs.runCommand`: fetch some environment, and run some command to the output. Very flexible and useful commands.

```nix
let
	pkgs = import <nixpkgs> {};
	env = {
		nativeBuildInputs = [ pkgs.cowsay ];
	};
in
pkgs.runCommand "cowsay-output" env ''
find "${pkgs.cowsay}/share/cowsay/cows" \
-name "*.cow" \
-exec cowsay -f {} "Hello Nix Users" >> $out \;
''
```

`pkgs.writeShellApplication`: What it does is to grab the environment, then build a kind of shell application using the text

```nix
pkgs.writeShellApplication {
	name = "show-nixos-org";

	runtimeInputs = with pkgs; [ curl w3m ];

	text = ''
		curl -s 'https://nixos.org | w3m -dump -T text/html
	'';
}
```

`pkgs.synlinkJoin`: Just take all the bin folders and expose them as one folder

```nix
pkgs.symlinkJoin {
	name = "myFavouriteApps";
	paths = with pkgs; [ hello cowsay fortune ];
}
```

## Composing nixpkgs

We need to modularize the project structure, because if we build a lot of small sandboxes instead of a large everything sandbox, then we enjoy better build speed when we modify something.

### Call Package Pattern

Here is an example of ./a/default.nix

```nix
{ stdenv, boost, openssl, withFeatureX ? false}:

stdenv.mkDerivation {
	name = "my-app";
	src = ./.;
	buildInputs = [
		boost
		openssl
	];
#...
}
```

Usage: pkgs.callPackage ./a/default.nix

An example would be the following default.nix:

```nix
{ stdenv, fetchzip, help2man }:

stdenv.mkDerivation {
  name = "hello";

  src = fetchzip {
    url = "https://gnu.mirror.constant.com/hello/hello-2.9.tar.gz";
    sha256 = "sha256-1aFStdB6F9qR8hch6QTZZQm5rgEhh1SbNIfFs61FsK8=";
  };

  patches = [
    ./hello-nix.patch
  ];

  nativeBuildInputs = [
    help2man
  ];
}
```

Question: Where did I get the stdenv, fetchzip and help2man from?

You use the call Package pattern, by using a release.nix to call

```nix
let
	source  = improt ./nix/tamal {};
	pkgs = import sources.nixpkgs {};
	hello-gcc = pkgs.callPackage ./default.nix {};
in
{
	inherit hello-gcc;
	hello-clang = hello-gcc.override{
	stdenv = pkgs.clangStdenv;
	};

	hello-arm = pkgs.pkgsCross.aarch64-multiplatform.callPackage ./default.nix {}
}
```

Now you can use `nix build release.nix -A hello-gcc / hello=clang`.

You can even cross-compile the program into arm system. Aren't you surprised? you should be

### How callPackage works

You can test it in nix repl.

```nix
cp = pkgs.lib.callPackage {a = 1; b = 10; c = 100;}

# cp kind of knows like hey I have these values, if you give me a function I can plug in.

f = {a , b} : a + b

cp f {} # would evaluate to 11

cp {{a, d}: a + d} {d = 1000;} # would evaluate to 1001

```

This is not really that interesting

```nix
f = {  x , y, z}: {result = x + y + z;}

myCallPackage = pkgs.lib.callPackageWith { x = 1; y = 10;}

foo = myCallPackage f {z = 100;}

foo.result

(foo.override {x = 2;}).result;

```

This is a core pattern. foo here rememebrs everything we have called and remembered the values.

### The use of override

Here is an example of what usePackager with override gives you

```nix
let pkgs = improt <nixpkgs> {};
	a = pkgs.callPackage ./a/default.nix {};
in
{
	inherit a;

	a-static = a.override {
		staticBuild = true;
		openssl = pkgs.openssl.override {static = true};
	};

	a-patchedversion = a.overrideAttrs (oldAttrs: {
		patches = oldAttrs.patches or [] ++ [
			./patches/specialstuff.patch
		];
	});
}
```

The override just taks an attrset as an argument, while the overrideAttrs taks a high level function that wors on a specific values?

So this is confusing, right? When to use what?

override changes the input of the callPackags, like stdenv, packageA, packageB. overrideAttrs change the things inside stdenv.mkDerivation!

And inside release.nix

```nix
{
	package1 = ...;
	package2 = ...;
	package3 = ...;
}

```

`nix-build release.nix` will build all the derivations. `nix-build release.nix -A package2` will only build package 2 as a derivaiton.

When you are using attrset overrides, a good pattern is always to use `old.xxx or [] ++ [pkgs.help2man]`. You do not want destructive rebuild, correct?

`pkgs.lib.optional true xxx` would return the list with xxx in it, while `pkgs.lib.optional false xxx` would return an empty list.

`pkgs.lib.optionals` is another method that returns the list because it also takes the list.

### Anti-Patterns

```nix
with import <nixpkgs> {};
with lib;

stdenv.MkDerivaiton[I {
	buildInputs = foo [a b c ];
}
```

Bad, name could clash, I dont know function used later is belong to what.

```nix
let
	pkgs = import <nixpkgs> {};
	inherit (pkgs) stdenv a b c;
	inherit (pkgs.lib) foo;
in
stdenv.MkDerivaiton[I {
	buildInputs = foo [a b c ];
}
```

Good, name is clear where it is from.

```nix
rec {
	x = 1;
	y = 2;
	z = x + y;
}
```

Bad, pointless.

```nix
let
	x = 1;
	y = 2;
in
{
	inherit x, y;
	z = x + y;
}
```

Good, very clean. Imagin doing this in a 500 lines of attrset, you will understand rec can bring chaos.

```nix
stdenv.mkDerivation rec{
	name = "bla";
	version = "1.2.3";

	src = someFetcher {
		url = "...${name}...${version}...";
		hash = "...";
	}
}
```

Surprisingly if you try to overrwrite the version, it does not change url

```nix
stdenv.mkDerivation (finalAttrs: {
  pname = "bla";
  version = "1.2.3";

  src = someFetcher {
    url = "...${finalAttrs.pname}...${finalAttrs.version}...";
    hash = "...";
  };
})
```

Good, override will work.

Only have one nixpkgs import.

Dont directly overwrite the whole phase, remember to add prehook and posthook.

Avoid nested packages call as it will create a lot of overrides.

### Import from Derivaiton

This is probably an anti-pattern. Mighty but with tradeoffs.

What it does is first use a nix to generate a nix file, then use another file to callPackages on the generated nix file.

```nix
# default.nix

let
  pkgs = import <nixpkgs> {};
  hello = pkgs.callPackage ./generate-nix-expr.nix {};
in
pkgs.callPackage "${hello}/hello.nix" {}
```

```nix
# generate-nix-expr.nix

{ runCommand }:

runCommand "gen-nix-expr" {} ''
  mkdir $out

  echo "generating nix expression"
  sleep 6 # simulate slow generation

  cat << EOF > $out/hello.nix

{ stdenv, hello }:
stdenv.mkDerivation {
  name = "hello2";
  src = hello.src;
}

EOF
```

The bad part is, a relevant change to the generator produces a new derivation/store location, even when executing that derivation ultimately generates the same file contents.

## Advanced Packaging topics

### Source filtering with lib.fileset

Here is a bad example.

```nix
stdenv.mkDerivation {
	pname = "bla";

	src = ./.;

	#...
}
```

Everything inside the src folder will be copied to Nix Store.

With source filters, we have more cache hits, and fewer rebuilds, and finally fewer and smaller sources copies into the nix store.

1. Solution 1

```nix
src = pkgs.lib.cleanSource ./.;
```

This will clean symlink, .o etc...

2. Solution 2

```nix
src = lib.cleanSourceWith {
	filter = path: _type: !lib.hasSuffix ".nix" path;
	src = lib.cleanSource ./.;
};
```

This filters out all the nix file, and when we are inside sandbox nix files are indeed not needed.

3. Standard

```nix
src = lib.fileset.toSource {
	root = ./.;
	fileset = lib.fileset.unions [
	./include
	./test
	./example
	./CMakeLists.txt
	./pkg-config.pc.cmake
	];
};
```

This defines all the files union that you actually want.

4. Only Copy source files with certain file type

```nix
let
	fs = lib.fileset;
	extensionOf = extensions: file:
		builtins.any file.hasExt extensions;
in
fs.toSource {
	root = ./.;
	fileset = fs.unions [
		./.latexmkrc
		(fs.Filefilter (extensionsOf [ "jpg" "pdf" "png" "tex"]) ./.)
	];
}
```

5. Subtract one file list from the other

```nix
let
	fs = lib.fileset;
	nixFiles = fs.fileFilter (file: file.hasExt "nix") ./.;
in
fs.toSource {
	root = ./.;
	fileset = fs.difference (fs.gitTracked ./.) nixFiles;
}
```

If you dont understand why some source files are not included, or included, you can use the following command

```nix
lib.fileset.traceVal
```

But if you start debugging it, it might be a sign that you are doing something too complex already...

### makeWrapper: your own preconfigured version of any program

```nix
let
	env = { nativeBuildInputs = [ pkgs.makeWrapper ]; };
	headless-jre = pkgs.runCommand "headless-jre" env ''
		mkdir -p $out/bin
		makeWrapper ${pkgs.jre}/bin/java $out/bin/java \
			--add-flags  "-Djava.awt.headless=true"
	'';
in
pkgs.plantuml.override { jre = headless-jre; }
```

What is happening here is simply, the headless-jre is being built by taking the name, then take the environemnt.
Then we take the shell command that copy the pkgs.jre's java bin into its own java bin. Also we add a flag here.

An example usage is, if you want to create a vim version to share with others, you can use

```nix
let
    pkgs = import <nixpkgs> { };
in
pkgs.runCommand "team-vim"
    {
        nativeBuildInputs = [ pkgs.makeWrapper ];
    }
    ''
    mkdir -p $out/bin

    makeWrapper ${pkgs.vim}/bin/vim $out/bin/team-vim \
        --add-flags "-N -u ${./vimrc}"
    ''
```

Then we can use `nix profile add ./result` to add it so that we can just call team-vim whenever we want.

You can also use `makeBinaryWrapper` which instead of creating a shell script it creates c code that got realized into a binary, and you can execute it.

### Dynamic patching with substituteInPlace

It allows for dynamic patching. You may think, okay why dont I just use `sed`. It is simply because it will give warning if it does not find the patch target.

```nix
substituteInPlace a.txt b.txt c.txt --replace-fail a b

# replace @x@ and @y@
export x=1
export y=2

substituteAll in.txt out.txt
substituteAllInPlace a.txt b.txt c.txt

```

### PatchShebangs: running scripts in the Nix sandbox

As a matter of fact, inside the nix sandbox you do not have /usr/bin or /bin/bash etc...
But patchShebangs will patch it for you if the thing you are looking for (Python, bash, Perl, whatever) is inside the path.

```nix
preBuild = ''
	patchShebangs ./scripts/
	./scripts/foo.sh
'';
```

But if you do not actually need to run the script during the build phase, then the fixup phase will automatically repoint the shebang to a path inside nix store.

### Cross Complilation

import nixpkgs with crossSystem for aarch64 builds

```nix
pkgs = import <nixpkgs> { };
systems = pkgs.lib.systems.examples;

aarch64Pkgs = import <nixpkgs> {
  crossSystem = system.aarch64-multiplatform;
};
```

the idea is that, for nativeBuildInputs, we use our system. for buildInputs, you are compiling for the target host.

So the mental model should be what we are doing is just patching for the buildInputs by making overrideAttrs.

TO make your package cross compilable, we should strictly use the distinction of nativeBuildInputs and buildInputs. We should also use `strictDeps = true`.

## Overlay

### The problem nixpkgs overlays solve

Suppose that we have a package that we want to build, a very simple one.

The package is called app and is directly dependent on libc. What I can do is to directly overrideAttrs libc into my verison of libc', and then I can override the app by making it use libc to build the package..

But if your package has a more complex dependency, then readding those overrides and overrideAttrs woudl be too redundant.

Overlay is the way to solve all these:

1. Add packages
2. Update/Change packages
3. All changes can affect pre-existing packages all along

### Overlay basics

Here is an initial example of overlay.nix

overlay.nix:

```nix
final: prev: {
    app = prev.callPackage ./app { };
}
```

nix-repl

```nix
pkgs = import <nixpkgs> {overlay = [ (import ./overlay.nix) ]}
:b pkgs.app
```

### Surgical overrides: patch one package without rebuilding the whole wolrd

```nix
final: prev: {
    opecv4 = prev.opencv4.override {
    enableGtk3 = true;
    enableTesseract = true;
};
}
```

But writing this = changes all the opencv4 instance in our building process intot this overridden stuff.

```nix
final: prev: {
    opencv4-xxx = final.opencv4.override {
        enableGtk3 = true;
        enableTesseract = true;
    };
    myApp  = prev.MyApp.override {
        opencv4 = final.opencv4-xxx;
    }
}
```

By using this, only myApp will be recompiled, also the opencv4-xxx maybe...

The reason why we are using final is to make sure that if more overlays are added, we want to enjoy those changes as well.

### Fixpoinrt recursion: how overlay really works

Will the following nix work?

```nix
fix = f : let x = f x; in x;
```

```nix
fix (s: {
  x = 1;
  y = s.x + 1;
})
```

It will work, nix knows that, since the function returns an attribute set, it will just give result as attribute set, but what is inside is not evaluated. x will be evaluted to 1, and y will be evaluated to 2, just like what you expect x will be evaluted to 1, and y will be evaluated to 2, just like what you expect.

The right mental model is, the nix is just describing a large DAG. We have a capped amount of memory to do that.

How does nix detect infinite recursion? When it visits the same node, it knows that it is no longer an DAG, so it will raise an exception.

### Nixpkgs Overlays - How to add one packages

Fix point function is just an elegant way to describe tis DAG feature.

Let's go back to the overlay function, we do not want to mdoify the final to create recursion.

RuleSet 1:

1. Use prev by default
2. Use final only if you reference one package from another source package.

Ruleset 2 (everything is overrideable):

1. Use final by default
2. Use prev only when you want to avoid recursion.

The advantage of ruleset 2 is that, when another overlay is added, because you are referring to the final, the second overlay will propogated to your final result.

### Overlay Composition

```nix
ovl1 = final: prev: { ... };
ovl2 = final: prev: { ... };

combined1 = pkgs.lib.composeExtensions ovl1 ovl2;
combined2 = pkgs.lib.composeManyExtensions [ ovl1 ovl2 ];
```

