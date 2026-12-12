# Capas, repositorios y casos de uso

Separa el controller, los casos de uso y la persistencia de las tareas con newman.

Tu `TasksController` hace de todo: lee la petición, decide las reglas (la prioridad por defecto, el título único, qué se puede borrar) y guarda las tareas en un mapa. En este paso separas esas responsabilidades por capas y dejas que newman conecte las piezas. La API no cambia: responde exactamente igual.

En este paso vas a:

- Crear un repositorio con una fuente local y un caso de uso por escritura.
- Declarar las dependencias de cada pieza con campos, y excluir con `newman:"-"` los que no lo son.
- Incorporar las reglas `*UseCase`, `*Repository` y `*DataSource` de `newman.yaml`.
- Entender `lifetime: auto`: cuándo un módulo es singleton y cuándo hay uno por petición.

## Módulos e inyección

Los controllers, casos de uso, repositorios, guards y middlewares pueden ser **módulos de newman**: structs normales que newman construye y conecta. Dos cosas hacen de un struct un módulo:

- **El sufijo de su nombre y una regla de `newman.yaml`.** La regla `structs: "*UseCase"` registra los tipos que terminan en `UseCase` en los paquetes de esa capa.
- **Sus campos son sus dependencias.** Un campo `tasks domain.TaskRepository` pide el repositorio que newman conecta con `//newman:bind`. Se buscan por tipo, no por nombre. Un campo que no es una dependencia se marca con `newman:"-"`.

Una dependencia sin proveedor o un ciclo produce un diagnóstico al generar.

Las escrituras recorren estas capas:

```text
TasksController → caso de uso → TaskRepository → TaskLocalDataSource
```

### `lifetime: auto`: singleton o una instancia por petición

En este paso el controller, los casos de uso y el repositorio usan `lifetime: auto`. Newman decide su alcance por sus dependencias:

| Vida | Cuándo | Qué significa |
| --- | --- | --- |
| singleton | el módulo no depende de nada de la petición | una sola instancia para toda la app, compartida por todas las peticiones |
| scoped | depende de algo por petición, como el `*http.Request` que trae cada petición a su scope | una instancia por petición, dentro de su scope |

En este paso los módulos son singletons. La fuente local comparte el mapa entre peticiones y lo protege con un mutex.

El alcance se propaga a quienes dependen del módulo. Los límites de cada capa están en [Estructura](https://docs.keltam.com/netman/docs/guias/estructura/).

**Archivos del proyecto`07-servicios/`**

- **cmd/**

  - **server/**

    - main_test.go
    - main.go
    - netman_gen_test.gogenerado
    - netman_gen.gogenerado
    - netman_scope_gen.gogenerado
    - newman_gen.gocambiagenerado
    - openapi.jsoncambiagenerado
- **internal/**

  - **tasks/**

    - **api/**

      - doc.go
      - newman_structs_gen.gocambiagenerado
      - problems.gocambia
      - tagman_gen.gogenerado
      - tasks_controller.gocambia
      - tasks_dto.go
      - tasks_mapper.gonuevo
    - **data/**

      - **datasource/**

        - doc.go
        - newman_structs_gen.gonuevogenerado
        - task_local_mapper.gonuevo
        - task_local_row.gonuevo
        - task_local.gonuevo
      - doc.go
      - newman_structs_gen.gonuevogenerado
      - task_repository.gonuevo
    - **domain/**

      - doc.go
      - errors.gonuevo
      - task_repository.gonuevo
      - task.gonuevo
    - **usecase/**

      - create_task.gonuevo
      - delete_task.gonuevo
      - doc.go
      - newman_structs_gen.gonuevogenerado
      - update_task.gonuevo
- AGENTS.md
- go.mod
- go.sumgenerado
- newman.yamlcambia

Respecto de `06-errores`: 14 nuevos, 6 cambian.generadolo escribe `go generate`: no se edita a mano.

## Separa en capas

1. **Prepara el repositorio y los casos de uso.** Corre los comandos desde la raíz de la app:

   **Terminal**

   ```
   $ go tool netman new repository --source local tasks Task
   $ go tool netman new usecase tasks CreateTask
   $ go tool netman new usecase tasks UpdateTask
   $ go tool netman new usecase tasks DeleteTask
   netman: created internal/tasks/data/datasource/task_local.go
   netman: created internal/tasks/data/datasource/task_local_mapper.go
   netman: created internal/tasks/data/datasource/task_local_row.go
   netman: created internal/tasks/data/task_repository.go
   netman: created internal/tasks/domain/errors.go
   netman: created internal/tasks/domain/task.go
   netman: created internal/tasks/domain/task_repository.go
   netman: updated newman.yaml
   netman: generated the code (3 files changed)
   netman: created internal/tasks/usecase/create_task.go
   netman: updated newman.yaml
   netman: generated the code (2 files changed)
   netman: created internal/tasks/usecase/update_task.go
   netman: generated the code (2 files changed)
   netman: created internal/tasks/usecase/delete_task.go
   netman: generated the code (2 files changed)
   ```

   El repositorio activa las reglas `*Repository` y `*DataSource`. El primer caso de uso activa `*UseCase`.

   **Cambios respecto de 06-errores+9−0**

   **newman.yaml**

   ```yaml
   # yaml-language-server: $schema=https://raw.githubusercontent.com/keltam-labs/newman/main/newman.schema.json
   version: 1
   rules:
     - structs: "*UseCase"
       packages: "example.com/tareas/internal/*/usecase"
       lifetime: auto
     - structs: "*Repository"
       packages: "example.com/tareas/internal/*/data"
       lifetime: auto
     - structs: "*DataSource"
       packages: "example.com/tareas/internal/*/data/datasource"
       lifetime: singleton
     - structs: "*Controller"
       packages: "example.com/tareas/internal/*/api"
       lifetime: auto
   ```
2. **Define el dominio.** `Task` concentra la regla de borrado para que se aplique al usar esa entidad desde cualquier entrada. El contrato del repositorio expresa las operaciones en términos de tareas. Los errores del dominio describen qué ocurrió y la API decide el status.

   **internal/tasks/domain/task.go**

   ```go
   package domain

   // Task representa una tarea y contiene su regla de borrado.
   type Task struct {
     ID       int64
     Title    string
     Done     bool
     Priority string
     Tags     []string
   }

   // CheckDeletion permite borrar solo las tareas completadas.
   func (t Task) CheckDeletion() error {
     if !t.Done {
       return &TaskNotDoneError{ID: t.ID}
     }
     return nil
   }
   ```

   **internal/tasks/domain/task_repository.go**

   ```go
   package domain

   import "context"

   // TaskRepository define las operaciones de persistencia de las tareas.
   type TaskRepository interface {
     // List devuelve todas las tareas ordenadas por id.
     List(ctx context.Context) []Task
     // Find busca una tarea por su id.
     Find(ctx context.Context, id int64) (Task, error)
     // Insert guarda una tarea nueva y le asigna su id.
     Insert(ctx context.Context, task Task) (Task, error)
     // Update guarda los cambios de una tarea existente.
     Update(ctx context.Context, task Task) (Task, error)
     // Remove borra una tarea por su id.
     Remove(ctx context.Context, id int64) error
   }
   ```

   **internal/tasks/domain/errors.go**

   ```go
   package domain

   import "fmt"

   // TaskNotFoundError indica que el id solicitado no existe.
   type TaskNotFoundError struct{ ID int64 }

   // Error devuelve el detalle del error.
   func (e *TaskNotFoundError) Error() string {
     return fmt.Sprintf("task %d does not exist", e.ID)
   }

   // TaskNotDoneError indica que la tarea todavía está pendiente.
   type TaskNotDoneError struct{ ID int64 }

   // Error devuelve el detalle del error.
   func (e *TaskNotDoneError) Error() string {
     return fmt.Sprintf("task %d is not done; complete it before deleting it", e.ID)
   }

   // TitleTakenError identifica la tarea que ya tiene el título solicitado.
   type TitleTakenError struct {
     ID    int64
     Title string
   }

   // Error devuelve el detalle del error.
   func (e *TitleTakenError) Error() string {
     return fmt.Sprintf("task %d has title %q: title taken", e.ID, e.Title)
   }
   ```
3. **Completa el repositorio y su fuente local.** El repositorio implementa el contrato y `//newman:bind` conecta esa implementación con quienes piden la interfaz. La fuente local singleton guarda las filas, protege el mapa con un mutex y carga las tres tareas de ejemplo en `Init`. Su mapper convierte las filas privadas a entidades y viceversa.

   **internal/tasks/data/task_repository.go**

   ```go
   package data

   import (
     "context"

     "example.com/tareas/internal/tasks/data/datasource"
     "example.com/tareas/internal/tasks/domain"
   )

   // TaskRepository implementa el repositorio de tareas con la fuente local.
   //
   //newman:bind domain.TaskRepository
   type TaskRepository struct {
     local *datasource.TaskLocalDataSource
   }

   // List devuelve todas las tareas ordenadas por id.
   func (r *TaskRepository) List(ctx context.Context) []domain.Task {
     return r.local.List(ctx)
   }

   // Find busca una tarea por su id.
   func (r *TaskRepository) Find(ctx context.Context, id int64) (domain.Task, error) {
     return r.local.Find(ctx, id)
   }

   // Insert guarda una tarea nueva y le asigna su id.
   func (r *TaskRepository) Insert(ctx context.Context, task domain.Task) (domain.Task, error) {
     return r.local.Insert(ctx, task)
   }

   // Update guarda los cambios de una tarea existente.
   func (r *TaskRepository) Update(ctx context.Context, task domain.Task) (domain.Task, error) {
     return r.local.Update(ctx, task)
   }

   // Remove borra una tarea por su id.
   func (r *TaskRepository) Remove(ctx context.Context, id int64) error {
     return r.local.Remove(ctx, id)
   }
   ```

   **internal/tasks/data/datasource/task_local.go**

   ```go
   package datasource

   import (
     "context"
     "maps"
     "slices"
     "sync"

     "example.com/tareas/internal/tasks/domain"
   )

   // TaskLocalDataSource guarda las filas en memoria entre peticiones.
   type TaskLocalDataSource struct {
     mu   sync.Mutex             `newman:"-"`
     rows map[int64]taskLocalRow `newman:"-"`
     next int64                  `newman:"-"`
   }

   // Init carga las tareas de ejemplo y prepara el siguiente id.
   func (s *TaskLocalDataSource) Init() {
     s.rows = map[int64]taskLocalRow{
       1: {ID: 1, Title: "Instalar netman", Done: true, Priority: "high", Tags: []string{"netman"}},
       2: {ID: 2, Title: "Escribir el primer controller", Priority: "normal", Tags: []string{"netman", "go"}},
       3: {ID: 3, Title: "Comprar café", Priority: "low", Tags: []string{"casa"}},
     }
     s.next = 4
   }

   // List devuelve todas las tareas ordenadas por id.
   func (s *TaskLocalDataSource) List(_ context.Context) []domain.Task {
     s.mu.Lock()
     defer s.mu.Unlock()

     out := make([]domain.Task, 0, len(s.rows))
     for _, id := range slices.Sorted(maps.Keys(s.rows)) {
       out = append(out, s.rows[id].toDomain())
     }
     return out
   }

   // Find busca una tarea por su id.
   func (s *TaskLocalDataSource) Find(_ context.Context, id int64) (domain.Task, error) {
     s.mu.Lock()
     defer s.mu.Unlock()

     row, ok := s.rows[id]
     if !ok {
       return domain.Task{}, &domain.TaskNotFoundError{ID: id}
     }
     return row.toDomain(), nil
   }

   // Insert guarda una tarea nueva y le asigna su id.
   func (s *TaskLocalDataSource) Insert(_ context.Context, task domain.Task) (domain.Task, error) {
     s.mu.Lock()
     defer s.mu.Unlock()

     task.ID = s.next
     if err := s.save(task); err != nil {
       return domain.Task{}, err
     }
     s.next++
     return task, nil
   }

   // Update guarda los cambios de una tarea existente.
   func (s *TaskLocalDataSource) Update(_ context.Context, task domain.Task) (domain.Task, error) {
     s.mu.Lock()
     defer s.mu.Unlock()

     if _, ok := s.rows[task.ID]; !ok {
       return domain.Task{}, &domain.TaskNotFoundError{ID: task.ID}
     }
     if err := s.save(task); err != nil {
       return domain.Task{}, err
     }
     return task, nil
   }

   func (s *TaskLocalDataSource) save(task domain.Task) error {
     for _, row := range s.rows {
       if row.ID != task.ID && row.Title == task.Title {
         return &domain.TitleTakenError{ID: row.ID, Title: row.Title}
       }
     }
     s.rows[task.ID] = s.fromDomain(task)
     return nil
   }

   // Remove borra una tarea por su id.
   func (s *TaskLocalDataSource) Remove(_ context.Context, id int64) error {
     s.mu.Lock()
     defer s.mu.Unlock()

     if _, ok := s.rows[id]; !ok {
       return &domain.TaskNotFoundError{ID: id}
     }
     delete(s.rows, id)
     return nil
   }
   ```

   **internal/tasks/data/datasource/task_local_row.go**

   ```go
   package datasource

   type taskLocalRow struct {
     ID       int64
     Title    string
     Done     bool
     Priority string
     Tags     []string
   }
   ```

   **internal/tasks/data/datasource/task_local_mapper.go**

   ```go
   package datasource

   import (
     "slices"

     "example.com/tareas/internal/tasks/domain"
   )

   func (r taskLocalRow) toDomain() domain.Task {
     return domain.Task{ID: r.ID, Title: r.Title, Done: r.Done, Priority: r.Priority, Tags: slices.Clone(r.Tags)}
   }

   func (*TaskLocalDataSource) fromDomain(t domain.Task) taskLocalRow {
     return taskLocalRow{ID: t.ID, Title: t.Title, Done: t.Done, Priority: t.Priority, Tags: slices.Clone(t.Tags)}
   }
   ```
4. **Completa los casos de uso.** Cada uno recibe su propio input y pide el repositorio del dominio. Crear asigna la prioridad por defecto. Actualizar carga la tarea y aplica los campos presentes. Borrar carga la tarea, comprueba `CheckDeletion` y llama a `Remove`.

   **internal/tasks/usecase/create_task.go**

   ```go
   package usecase

   import (
     "context"

     "example.com/tareas/internal/tasks/domain"
   )

   // CreateTaskInput contiene los datos de una tarea nueva.
   type CreateTaskInput struct {
     Title    string
     Priority string
     Tags     []string
   }

   // CreateTaskUseCase crea una tarea.
   type CreateTaskUseCase struct {
     tasks domain.TaskRepository
   }

   // Execute asigna la prioridad por defecto y guarda la tarea.
   func (u *CreateTaskUseCase) Execute(ctx context.Context, in CreateTaskInput) (domain.Task, error) {
     task := domain.Task{Title: in.Title, Priority: in.Priority, Tags: in.Tags}
     if task.Priority == "" {
       task.Priority = "normal"
     }
     return u.tasks.Insert(ctx, task)
   }
   ```

   **internal/tasks/usecase/update_task.go**

   ```go
   package usecase

   import (
     "context"

     "example.com/tareas/internal/tasks/domain"
   )

   // UpdateTaskInput contiene el id y los cambios solicitados.
   type UpdateTaskInput struct {
     ID       int64
     Title    *string
     Done     *bool
     Priority *string
   }

   // UpdateTaskUseCase modifica una tarea existente.
   type UpdateTaskUseCase struct {
     tasks domain.TaskRepository
   }

   // Execute carga la tarea, aplica los cambios presentes y la guarda.
   func (u *UpdateTaskUseCase) Execute(ctx context.Context, in UpdateTaskInput) (domain.Task, error) {
     task, err := u.tasks.Find(ctx, in.ID)
     if err != nil {
       return domain.Task{}, err
     }
     if in.Title != nil {
       task.Title = *in.Title
     }
     if in.Done != nil {
       task.Done = *in.Done
     }
     if in.Priority != nil {
       task.Priority = *in.Priority
     }
     return u.tasks.Update(ctx, task)
   }
   ```

   **internal/tasks/usecase/delete_task.go**

   ```go
   package usecase

   import (
     "context"

     "example.com/tareas/internal/tasks/domain"
   )

   // DeleteTaskInput identifica la tarea que se quiere borrar.
   type DeleteTaskInput struct {
     ID int64
   }

   // DeleteTaskUseCase borra una tarea completada.
   type DeleteTaskUseCase struct {
     tasks domain.TaskRepository
   }

   // Execute carga la tarea y la borra si cumple la regla del dominio.
   func (u *DeleteTaskUseCase) Execute(ctx context.Context, in DeleteTaskInput) error {
     task, err := u.tasks.Find(ctx, in.ID)
     if err != nil {
       return err
     }
     if err := task.CheckDeletion(); err != nil {
       return err
     }
     return u.tasks.Remove(ctx, task.ID)
   }
   ```
5. **Conecta el controller.** Para las lecturas basta el contrato del repositorio. Para las escrituras llama a los casos de uso. El mapper de la API transforma los DTO en inputs y las entidades en respuestas. La traducción a problemas HTTP también queda en `api`.

   **internal/tasks/api/tasks_mapper.go**

   ```go
   package api

   import (
     "example.com/tareas/internal/tasks/domain"
     "example.com/tareas/internal/tasks/usecase"
   )

   func toOut(t domain.Task) Task {
     return Task{ID: t.ID, Title: t.Title, Done: t.Done, Priority: t.Priority, Tags: t.Tags}
   }

   func (in CreateTaskIn) toInput() usecase.CreateTaskInput {
     return usecase.CreateTaskInput{Title: in.Body.Title, Priority: in.Body.Priority, Tags: in.Body.Tags}
   }

   func (in UpdateTaskIn) toInput() usecase.UpdateTaskInput {
     return usecase.UpdateTaskInput{ID: in.ID, Title: in.Body.Title, Done: in.Body.Done, Priority: in.Body.Priority}
   }

   func (in DeleteTaskIn) toInput() usecase.DeleteTaskInput {
     return usecase.DeleteTaskInput{ID: in.ID}
   }
   ```

   **Cambios respecto de 06-errores+21−9**

   **internal/tasks/api/problems.go**

   ```go
   package api

   import (
     "fmt"
     "errors"
     "net/http"

     "example.com/tareas/internal/tasks/domain"

     "github.com/keltam-labs/netman"
   )

   // taskNotDone es un *netman.Problem propio: con Type y Title, el cliente
   // distingue este 409 de los demás sin leer el detalle.
   func taskNotDone(id int64) *netman.Problem {
     return &netman.Problem{
       Status: http.StatusConflict,
       Type:   "https://example.com/problems/task-not-done",
       Title:  "Task not done",
       Detail: fmt.Sprintf("task %d is not done; complete it before deleting it", id),
   func problem(err error) error {
     var missing *domain.TaskNotFoundError
     var pending *domain.TaskNotDoneError
     var taken *domain.TitleTakenError
     switch {
     case errors.As(err, &missing):
       return netman.NotFound("%s", missing)
     case errors.As(err, &pending):
       return &netman.Problem{
         Status: http.StatusConflict,
         Type:   "https://example.com/problems/task-not-done",
         Title:  "Task not done",
         Detail: pending.Error(),
       }
     case errors.As(err, &taken):
       return netman.Conflict("a task titled %q already exists", taken.Title).WithCause(err)
     default:
       return err
     }
   }
   ```

   **Cambios respecto de 06-errores+24−114**

   **internal/tasks/api/tasks_controller.go**

   ```go
     "context"
     "errors"
     "fmt"
     "maps"
     "slices"
     "sync"

     "github.com/keltam-labs/netman"
     "example.com/tareas/internal/tasks/domain"
     "example.com/tareas/internal/tasks/usecase"
   )

   // TasksController atiende las rutas de las tareas. Por ahora las guarda él
   // mismo, en memoria: newman lo crea una sola vez (es singleton), así que
   // todas las peticiones ven el mismo mapa, y el mutex lo protege.
   // TasksController atiende las rutas de las tareas.
   type TasksController struct {
     mu    sync.Mutex     `newman:"-"`
     tasks map[int64]Task `newman:"-"`
     next  int64          `newman:"-"`
     tasks  domain.TaskRepository
     create *usecase.CreateTaskUseCase
     update *usecase.UpdateTaskUseCase
     delete *usecase.DeleteTaskUseCase
   }

   // Init corre una vez, después de que newman crea el controller: deja unas
   // tareas de ejemplo.
   func (c *TasksController) Init() {
     c.tasks = map[int64]Task{}
     c.next = 1
     for _, t := range []Task{
       {Title: "Instalar netman", Done: true, Priority: "high", Tags: []string{"netman"}},
       {Title: "Escribir el primer controller", Priority: "normal", Tags: []string{"netman", "go"}},
       {Title: "Comprar café", Priority: "low", Tags: []string{"casa"}},
     } {
       t.ID = c.next
       c.next++
       c.tasks[t.ID] = t
     }
   }

   // List devuelve las tareas pendientes, o las completadas con ?done=true,
   func (c *TasksController) List(ctx context.Context, in ListTasksIn) ([]Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     out := []Task{}
     for _, id := range slices.Sorted(maps.Keys(c.tasks)) {
       t := c.tasks[id]
       if t.Done != in.Done || !hasAll(t.Tags, in.Tags) {
     for _, task := range c.tasks.List(ctx) {
       if task.Done != in.Done || !hasAll(task.Tags, in.Tags) {
         continue
       }
       out = append(out, t)
       out = append(out, toOut(task))
     }
     return out, nil
   }

   // hasAll dice si have tiene todas las etiquetas de want.
   func hasAll(have, want []string) bool {
     for _, tag := range want {
       if !slices.Contains(have, tag) {
         return false
       }
     }
     return true
   }

   // Get devuelve una tarea.
   //
   //netman:get /tasks/{id}
   func (c *TasksController) Get(ctx context.Context, in GetTaskIn) (Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     t, ok := c.tasks[in.ID]
     if !ok {
       return Task{}, netman.NotFound("task %d does not exist", in.ID)
     }
     return t, nil
     task, err := c.tasks.Find(ctx, in.ID)
     return toOut(task), problem(err)
   }
   func (c *TasksController) Create(ctx context.Context, in CreateTaskIn) (Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     t := Task{ID: c.next, Title: in.Body.Title, Priority: in.Body.Priority, Tags: in.Body.Tags}
     if t.Priority == "" {
       t.Priority = "normal"
     }
     if err := c.save(t); err != nil {
       return Task{}, saveError(err, t.Title)
     }
     c.next++
     return t, nil
     task, err := c.create.Execute(ctx, in.toInput())
     return toOut(task), problem(err)
   }
   func (c *TasksController) Update(ctx context.Context, in UpdateTaskIn) (Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     t, ok := c.tasks[in.ID]
     if !ok {
       return Task{}, netman.NotFound("task %d does not exist", in.ID)
     }
     if in.Body.Title != nil {
       t.Title = *in.Body.Title
     }
     if in.Body.Done != nil {
       t.Done = *in.Body.Done
     }
     if in.Body.Priority != nil {
       t.Priority = *in.Body.Priority
     }
     if err := c.save(t); err != nil {
       return Task{}, saveError(err, t.Title)
     }
     return t, nil
     task, err := c.update.Execute(ctx, in.toInput())
     return toOut(task), problem(err)
   }

   // Delete borra una tarea completada. Con 204 la respuesta no tiene cuerpo: el handler
   // devuelve struct{}.
   // Delete borra una tarea completada. Con 204 la respuesta no tiene cuerpo:
   // el handler devuelve struct{}.
   //
   //netman:delete /tasks/{id}
   //netman:status 204
   func (c *TasksController) Delete(ctx context.Context, in DeleteTaskIn) (struct{}, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     t, ok := c.tasks[in.ID]
     if !ok {
       return struct{}{}, netman.NotFound("task %d does not exist", in.ID)
     }
     if !t.Done {
       return struct{}{}, taskNotDone(t.ID)
     }
     delete(c.tasks, in.ID)
     return struct{}{}, nil
     return struct{}{}, problem(c.delete.Execute(ctx, in.toInput()))
   }

   // errTitleTaken es el error de save cuando otra tarea tiene el mismo título.
   var errTitleTaken = errors.New("title taken")

   // save guarda t si ninguna otra tarea tiene su título. Se llama con el
   // mutex tomado.
   func (c *TasksController) save(t Task) error {
     for _, other := range c.tasks {
       if other.ID != t.ID && other.Title == t.Title {
         return fmt.Errorf("task %d has title %q: %w", other.ID, t.Title, errTitleTaken)
   func hasAll(have, want []string) bool {
     for _, tag := range want {
       if !slices.Contains(have, tag) {
         return false
       }
     }
     c.tasks[t.ID] = t
     return nil
     return true
   }

   // saveError convierte un error de save en el de la respuesta.
   func saveError(err error, title string) error {
     if errors.Is(err, errTitleTaken) {
       // El cliente ve el 409; la causa, con el id de la otra tarea, queda
       // en la línea de log de la petición.
       return netman.Conflict("a task titled %q already exists", title).WithCause(err)
     }
     return err // cualquier otro error es un 500 sin detalles para el cliente
   }
   ```
6. **Comprueba el contrato HTTP.** Ejecuta las pruebas de `cmd/server/main_test.go` para comprobar que la API responde igual.

## Genera y prueba

**Terminal**

```
$ go generate ./...
netman: written newman_gen.go
netman: written ./internal/tasks/api/newman_structs_gen.go
netman: written ./internal/tasks/data/datasource/newman_structs_gen.go
netman: written ./internal/tasks/usecase/newman_structs_gen.go
netman: written openapi.json
```

Los archivos de newman se actualizan con los módulos y sus dependencias. Las rutas conservan sus contratos HTTP.

**Terminal**

```
$ go test ./...
ok   example.com/tareas/cmd/server 0.344s
```

## Pruébalo

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `07-servicios` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

GET`/tasks`

Las mismas respuestas que antes: cambió cómo está organizado el código, no la API.

Respuesta grabada

200 OK

**content-type:**

application/json

```
[
  {
    "id": 2,
    "title": "Escribir el primer controller",
    "done": false,
    "priority": "normal",
    "tags": [
      "netman",
      "go"
    ]
  },
  {
    "id": 3,
    "title": "Comprar café",
    "done": false,
    "priority": "low",
    "tags": [
      "casa"
    ]
  }
]
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks'
```

Petición

POST`/tasks`

El controller llama a TasksService.Create, que llama a TasksRepository.Insert.

**Content-Type:**

application/json

```
{
  "title": "Separar en capas",
  "tags": [
    "netman"
  ]
}
```

Respuesta grabada

201 Created

**content-type:**

application/json

```
{
  "id": 4,
  "title": "Separar en capas",
  "done": false,
  "priority": "normal",
  "tags": [
    "netman"
  ]
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/tasks' \
  -H 'Content-Type: application/json' \
  --data-raw '{"title":"Separar en capas","tags":["netman"]}'
```

Petición

POST`/tasks`

El repositorio devuelve errTitleTaken, como un índice único; el service lo convierte en un 409.

**Content-Type:**

application/json

```
{
  "title": "Separar en capas"
}
```

Respuesta grabada

409 Conflict

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "a task titled \"Separar en capas\" already exists"
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/tasks' \
  -H 'Content-Type: application/json' \
  --data-raw '{"title":"Separar en capas"}'
```

Petición

DELETE`/tasks/4`

La regla ahora vive en TasksService.Delete.

Respuesta grabada

409 Conflict

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "https://example.com/problems/task-not-done",
  "title": "Task not done",
  "status": 409,
  "detail": "task 4 is not done; complete it before deleting it"
}
```

**Equivalente con curl**

```
curl -i -X DELETE 'http://localhost:8080/tasks/4'
```

Petición

GET`/tasks/4`

Respuesta grabada

200 OK

**content-type:**

application/json

```
{
  "id": 4,
  "title": "Separar en capas",
  "done": false,
  "priority": "normal",
  "tags": [
    "netman"
  ]
}
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks/4'
```

Las respuestas son las mismas que en el paso anterior. Lo que cambió es por dónde pasan:

- **Listar:** el controller lee del repositorio y aplica los filtros.
- **Crear:** el caso de uso pone la prioridad `normal` y la fuente local asigna el id 4.
- **Crear otra con el mismo título:** la API traduce `TitleTakenError` a un 409.
- **Borrar una tarea pendiente:** el dominio decide si se puede borrar y la API traduce el error al problema con tipo propio.
- **Una tarea:** la tarea 4 sigue disponible en la fuente local singleton.

Punto de control

- `go generate ./...` termina sin errores ni avisos.
- `NewTasksController` recibe el repositorio y los tres casos de uso.
- `curl localhost:8080/tasks` devuelve las tareas 2 y 3.
- Las pruebas pasan con el mismo `cmd/server/main_test.go`.

`go test ./...`

## Errores frecuentes

- Si falta la regla de un módulo que el controller necesita, newman informa NM401. Si agregas una regla que todavía no cubre ningún tipo, informa NM603.
- Si falta `newman:"-"` en un campo de estado como el mutex de la fuente, newman intenta resolverlo como dependencia y también informa NM401.
- Si el repositorio acaba dependiendo de un caso de uso que a su vez lo necesita, newman muestra el ciclo completo con NM405.
- Si `api` importa `data`, netman avisa con [NT401](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt401). El controller usa `domain.TaskRepository` y newman inyecta su implementación.
- Los tags JSON van en los DTOs. Agregar `json:"id"` a `domain.Task.ID` emite [NT402](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt402).

  ```text
  internal/tasks/domain/task.go:5:17: netman: warning: domain field declares a json tag; move it to an api or datasource type (NT402)
  ```

Los códigos `NMxxx` son de newman. netman los muestra en la misma lista que los suyos (`NTxxx`) y los de tagman (`TMxxx`).

## Repaso

Comprueba lo que aprendisteCon `lifetime: auto`, ¿qué vida tiene `CreateTaskUseCase` en este paso?

- Uno por petición, como todos los casos de uso

- Singleton, porque no depende de nada de la petición

- Uno nuevo cada vez que el controller lo usa

Con `lifetime: auto`, un módulo es **singleton** salvo que dependa de algo por petición, como el `*http.Request` que trae cada petición. `CreateTaskUseCase` solo depende del repositorio, que tampoco depende de la petición.Comprueba lo que aprendiste¿Para qué sirve `newman:"-"` en los campos de `TaskLocalDataSource`?

- Para que el campo no salga en el JSON

- Para que newman no tome el campo por una dependencia

- Para que el campo sea una instancia por petición

Cada campo de un módulo es una dependencia que newman busca por su tipo. `newman:"-"` marca el estado propio del módulo (el mutex, el mapa): sin él, newman buscaría un `sync.Mutex` y fallaría con NM401.

## Resumen

- Controller, casos de uso, repositorio y fuente local son módulos de newman: el sufijo del nombre y su regla de `newman.yaml` los registran.
- Cada campo de un módulo es una dependencia, por tipo; `newman:"-"` marca los que no lo son.
- newman escribe los constructores (`newman_structs_gen.go`) y el contenedor (`newman_gen.go`) al generar; un `Init()` corre después de construir.
- Con `lifetime: auto`, un módulo es singleton salvo que dependa de algo de la petición; entonces hay una instancia por petición.
- Un módulo sin regla es NM401, una regla sin tipos es el aviso NM603, y un ciclo es NM405.

[Siguiente · paso 8GuardsUn AuthGuard con Allow(ctx, r) y //netman:use.](https://docs.keltam.com/netman/docs/tutorial/08-guards/)
