# reactive_mvvm

Reactive MVVM seeks to solve the fundamental issues with flutter state management especially revolving around forms by formalizing the relationship between updates of forms versus pages/views and even specific fields.

It works similarly to bloc pattern using a model for managing forms similar to other mvvm libraries at the same time, but eliminates the enormous boilerplate required to make bloc pattern work correctly with forms without causing issues, and provide flexibility to refresh based on specific changes while allowing you to listen to other changes that might be important to you.

Form management formalizes validation, saving and state management integration as well ensuring that saves and validation are completely integrated with your state management on forms.

Reactive MVVM uses rxjs internally and allows create custom wrappers for any other controls that aren't included with a few lines of code that will then work wtih Reactive MVVM's form state management.

## Getting Started

TODO

## License

`reactive-mvvm` is **source-available** under the
[Objective Holdings Source-Available License 1.0](https://github.com/Objective-Holdings-Inc/reactive-mvvm/blob/main/LICENSE.md) (`LicenseRef-Objective-Holdings-SAL-1.0`). It is not open
source.

- **Free to use** as a dependency of your own product or service, for individuals and for organizations whose group
  (the organization plus every company it controls, is controlled by, or shares control with), in its last completed
  fiscal year, had gross revenue of US$30 million or less **and** raised US$30 million or less in equity or debt
  financing.
- **Commercial license required** if either figure is above US$30 million. You have 90 days after the end of the fiscal
  year in which you crossed it. Contact `licensing@git.objective.holdings`.
- **No forks, ports or competing libraries**, for anyone, except a temporary fork used only to send us a pull request.
- **Contributions welcome** under our [Contributor License Agreement](https://github.com/Objective-Holdings-Inc/reactive-mvvm/blob/main/CLA.md). See [CONTRIBUTING.md](https://github.com/Objective-Holdings-Inc/reactive-mvvm/blob/main/CONTRIBUTING.md).

This summary is not the license. [LICENSE.md](https://github.com/Objective-Holdings-Inc/reactive-mvvm/blob/main/LICENSE.md) is the binding text.

Versions published before 2026-12-29 (up to commit
`a99772409f0ea44bc85c0e4481d9a19f06204afb`) were released under the Apache 2.0 License and remain under it, for those versions
only.
