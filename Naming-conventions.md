## Why this wiki entry

Because naming stuff in Symfony is hard.
Literally everthing needs an identifiers, yet no conventions are in place by the framework itself.

### Naming a Route

You find the feature the route is located under at the start.
For example `study` or `security`.
After these fixed parts you are free to name for your context.
Every feature should be organized in one Controller.
Within each Controller you will have methods that responds to your routes.
If your method serves a template it should end on `Action`.
For Api serving method please use `Call`.
Your route name should be identical to your method name without any additional suffixes or dynamic elements.
This means:

```yaml
Study-sample:
  path: /studies/{uuid}/sample
  controller: App\View\Controller\StudyController::sampleAction
```

### Naming Templates

All templates are located within the `source/View/Templates` folder.
Everything you render out we call a page and will be located in `Pages`.
Notice, there are currently no coventions for `Layouts` and `Components`.
Each feature will have its own folder and each template will be named accordingly to the route.
All of the above applied you end up with template paths that read like a route!

```php
 public function sampleAction(string $uuid, Request $request): Response
    {
        // Do stuff here

        return $this->render('Pages/Study/sample.html.twig', [
            'form' => $form->createView(),
            'experiment' => $entityAtChange,
        ]);
    }

```