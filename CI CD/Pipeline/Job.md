Job - задача. Задача обязательно вложена в [стадию](Stage) [пайплайна](Pipeline). 

Синтаксис Job выглядит следующим образом, достаточно не интуитивно (имея ввиду вложенность stage -> jobs):

```yaml
build-template:
	stage: build
	script:
		- command 1
		- command 2
		- command 3
```

- `build-template` - это название job.
- `stage: build` - это указание, к какой стадии stage относиться задача.
- `- command` - это команда, которая должна выполнятся.