# Main files

Main.ff
```
#!/path/to/firefly
#firefly 0 unsafe
#mirror https://mymirror/mirror
#safe HashMap ahnfelt/hashmap 2 3
#trust What ahnfelt/whatisthis =1.3.4
#trust Control ahnfelt/control 0 1

function main(system) {
  // Do things
}
```

`firefly Main.ff`
Runs Main.ff, getting the requested compiler and packages, checking safety and trust, etc. based on the directives. Generates a version lockfile `.Main.ff.versions`. If there's no `main` function, builds a library.
