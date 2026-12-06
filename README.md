# Open Web Desktop workspace

Official workspace of Open Web Desktop. Each project is included as a Git submodule; its source and history remain in its canonical repository.

This repository does not combine project histories. It records exact commits for the linked repositories and checks them out into a consistent layout.

## Clone the complete workspace

```sh
git clone --recurse-submodules git@github.com:owdproject/workspace.git
```

If the workspace was cloned without submodules:

```sh
git submodule update --init --recursive
```

The clone checks out the commits pinned by this workspace. To move submodules to newer upstream commits, update them deliberately and commit the new pointers here.

## Repository map

The framework is the top-level grouping. Within a framework, `desktop` names its reference desktop suite; `apps`, `modules`, and `themes` contain packages for that desktop. The owner is shown in the repository URL, rather than adding an extra directory level to the repository itself.

```text
OpenWebDesktop/                      # Git root; remote owdproject/workspace
├── core/                         # shared desktop engine
├── suites/                       # complete assembled experiences
│   └── atproto-os/
├── nuxt/
│   ├── desktop/                  # Nuxt reference desktop suite
│   ├── desktop-template/
│   ├── apps/
│   ├── modules/
│   ├── themes/
│   └── integrations/             # framework integration packages, not OWD modules
├── react/
│   ├── desktop/                  # React reference desktop suite
│   ├── apps/
│   ├── modules/
│   ├── themes/
│   └── integrations/
├── angular/
│   ├── desktop/
│   ├── apps/
│   ├── modules/
│   ├── themes/
│   └── integrations/
├── astro/
│   ├── desktop/
│   └── integrations/
├── svelte/
│   ├── desktop/
│   └── integrations/
├── vue/
│   ├── desktop/
│   └── integrations/
├── shared/
    └── modules/                  # framework-independent OWD modules
└── tools/
    ├── cli/
    └── create-owd/
```

`.gitmodules` contains the actual Git links. [`repos.yml`](./repos.yml) adds framework and role metadata; [`suites.yml`](./suites.yml) records the current suite composition.

## Repository conventions

- Each project directory is a Git submodule pointing to its canonical repository.
- `kind` describes the repository's role in OWD. A framework integration is not classified as an OWD module just because it has `module` in its package name.
- `framework: shared` means the package is not tied to one UI framework.
- `plugins` is reserved for standalone plugin repositories. No such repositories are currently inventoried.
- The workspace does not execute setup scripts from submodules during clone.

## Contributing

When adding a repository, add it as a submodule and update `repos.yml`. Keep secrets, local filesystem paths, and credentials out of this repository.

## License

The MIT License in this repository applies to the workspace metadata and configuration only. Each submodule keeps its own license; this repository does not relicense their source code.
