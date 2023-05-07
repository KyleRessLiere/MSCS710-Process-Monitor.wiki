# Front End Overview

## Main Patterns and Features used in the Front End

### MVVM Design Pattern

The main pattern being used in the front end is [MVVM](https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm). MVVM, or Model View ViewModel is a way of structuring a frontend code base so the data, user interface, and logic driving the connection betwen the two are seperated into different pieces. The model is responsible for maintaining the data being manipulated, the view is responsible for displaying the current state to the user and allowing for interaction, and the ViewModel is responsible for handling the user interactions and implementing any business logic that is relevant. These portions of code are seperated in the client into their own folders. Each resource within the resource monitor has their own version(s) of each of these three structures. For example, Memory has a view called  `MemoryView.axaml`, a Model called `MemoryUsagePollDto.cs`, and a ViewModel called `MemoryViewModel.cs`. It should be noted that using DTOs as models is not normal, however this will be discussed later. Another more complicated example would be the Network screen.

Like the Memory screen, the Network screen also has a view and a view model, however the Model portion of its logic is a bit more complicated. The Network screen has a DTO-like object with the basic pieces of data from the service, as well as a seperate type of model called `NetworkStatsContainer.cs`. A DTO, or Data Transfer Object, is a concept used to describe the serializable objects sent between systems. This class type is used to maintain the data for each record displayed on the Network screen as another network device. It would be possible for this logic to be computed by the view model directly, however it is best to maintain as much separation of responsibility as possible. This way, it is easier to read and maintain as the logic for a specific item is all in one place instead of spread among many files.

### Client Factories

Instead of having the View Models call the service api directly, the interaction logic between the client and server is handled by Client Factories.These Client Factories are responsible for communicating between client and server while translating the data into a format that is useful to the recpient. For example, take a look at this factory method from the processes factory `ProcessFactory.cs`
```C#
     public async Task<List<ProcessPoll>> GetRunningProcessesAsync() {
            try {
                using (var client = new HttpClient()) {
                    var response = await client.GetAsync(MMConstants.BaseApiUrl + "/processes/latest");

                    if (response?.IsSuccessStatusCode ?? false) {
                        var responseContent = await response.Content.ReadAsStringAsync();

                        var result = JsonConvert.DeserializeObject<List<ProcessDto>>(responseContent);

                        var mappedResult = result.Select(p => p.ToModel()).ToList();

                        return mappedResult;
                    }

                    throw new HttpRequestException("An error occured making a get request to the Latest Processes endpoint.");
                }
            } catch (Exception ex) {
                _logger.Error(ex);
                throw;
            }
     }
```
This method is making a call to the service api to get the latest processes, deserializing, and transforming each object into something that is usable by the client. Here's a quick overview of the process that occurs for a successful call:

1.  ```C#
    var responseContent = await response.Content.ReadAsStringAsync();
    ``` 
    - Read in the response content as a JSON string
2.  ```C#
    var result = JsonConvert.DeserializeObject<List<ProcessDto>>(responseContent);
    ```
    - Knowing that the response comes in as a json array of process polls, deserialize the json into ProcessDto objects. 
3.  ```C#
    var mappedResult = result.Select(p => p.ToModel()).ToList();
    ```
    - Using Linq, map each object to a usable UI model of type `ProcessPoll`.
4. Return the list of mapped objects

Another thing to note is that the mapping process is not done for every type of data object returned from the service. In many cases, like in `MemoryFactory.cs`, there is no real need to alter the strucuture of the returned data since it will only be used as a data source for graphs. On the other hand, with data such as the processes, the returned polls from this factory will also then be transformed within the `ProcessViewModel.cs`. This transformation is not done in the factory because the resulting final data structure is only relevant to that one view model. The process poll data is used in other places besides just that screen, and returning that object could cause issues. This is a good example of why having seperation of logic is so important.

### Dependency Injection
Writing an application using DI helps to create an environment where each discrete portion of the code is seperated in its responsibility. By having the viewmodels only aware of the actual usable functionality of the factory, it makes testing and updating the dependencies much easier. As long as the defined interface does not change, it has no effect on the code implementing it as a dependency. For example, the constructor for the ProcessViewModel is `ProcessViewModel(IProcessFactory factory, ILog logger)`. At run time, the necessary dependencies are passed to the viewmodel, and within the code of the viewmodel, it is only referencing methods and attributes defined on the interface. For this reason, as long as the interface itself does not change, the impementation of the factory itself has no affect on the viewmodel.


### UI Components

For the user interface of the metrics monitor, it was important to find a solid existing package to use for graphs and charts. Since a monitor program is inherently very data heavy, finding a good set of existing code to use to display data was vital. At the base our UI is built on [Avalonia UI](https://avaloniaui.net/). Avalonia UI is in some ways a superset of .net Framework's WPF made to be compatible with more than just Windows devices. For us, being able to have Mac versions availible for this program was essential. Along with pure Avalonia UI, we also implement [LvCharts](https://lvcharts.com/docs/avalonia/2.0.0-beta.700/gallery) for our more complex graphs and charts. These components consist of axaml elements as well as objects that sit on the view models to back the interactions with those components.

 In a couple of places, these binding components are wrapped in their own models in order to isolate all of the UI components for one element in one place. This was especially necessary on the Overview screen where there were a large amount of seperate UI elements that needed to be updated with data at the same time. These objects can be found within the [Models](https://github.com/KyleRessLiere/MSCS710-Process-Monitor/tree/main/frontend/Metrics-Monitor/Metrics-Monitor/Models) directory of the front end code base. An example of this kind of object is [ChartContainer.cs](https://github.com/KyleRessLiere/MSCS710-Process-Monitor/blob/main/frontend/Metrics-Monitor/Metrics-Monitor/Models/Overview/ChartContainer.cs). This class contains all binding UI components necessary for a chart to be displayed, as well as the logic for properly maintaining the set of data.


 ### Bits and Pieces
 - Testing is done using [Moq](https://www.nuget.org/packages/Moq) and [NUnit](https://nunit.org/) within the [MetricsMonitorTests](https://github.com/KyleRessLiere/MSCS710-Process-Monitor/tree/main/frontend/Metrics-Monitor/MetricsMonitorClientTests) directory.
 - Dependency Injection and Inversion are done using [Splat](https://www.reactiveui.net/docs/handbook/dependency-inversion/)

- ### Startup Process
    1. Main thread starts initialization on App.axaml.cs.
    2. `DataFactoryBootstrapper` is initialized, loading all dependencies into the dependency resolver.
    3. `MainWindowViewModel` is created and injected with dependencies using [`WorkspaceFactory`](https://github.com/KyleRessLiere/MSCS710-Process-Monitor/blob/main/frontend/Metrics-Monitor/Metrics-Monitor/WorkspaceFactory.cs). This viewmodel is also set as the data context of MainWindowView, the main application view.
        1. MainWindowViewModel will also create the other 5 sub view models using `WorkspaceFactory` and attach them to its own data.
    4. The main binding hooks and view locators are added to the dependency resolver.
    5. the main thread is set to Avalonia's scheduler.
    
    


