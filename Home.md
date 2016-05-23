In this exercise, we're going to interact with the GitHub API using Retrofit and RxJava. Specifically, we will be displaying a list of starred repositories for a given user.

## Steps

### Step 1: Project Set-Up

* Start by cloning this repository:

```
git clone https://github.com/arriolac/GithubRxJava.git
```

* Include Retrofit and RxJava in `app/build.gradle`

```
dependencies {
    compile 'com.squareup.retrofit2:retrofit:2.0.2'
    compile 'io.reactivex:rxandroid:1.2.0'
    compile 'io.reactivex:rxjava:1.1.5'
	...
}
```

### Step 2: Create Data Object/s

* Create the `GitHubRepo` data object class. This class encapsulates a repository in GitHub (the network response contains more data but we're only interested in a subset of that).

```
public class GitHubRepo {

    public final int id;
    public final String name;
    public final String htmlUrl;
    public final String description;
    public final String language;
    public final int stargazersCount;

    public GitHubRepo(int id, String name, String htmlUrl, String description, String language, int stargazersCount) {
        this.id = id;
        this.name = name;
        this.htmlUrl = htmlUrl;
        this.description = description;
        this.language = language;
        this.stargazersCount = stargazersCount;
    }
}
```

### Step 3: Set-Up Retrofit

* Create the `GitHubService` interface. We will pass this interface into Retrofit and retrofit will create an implementation of `GitHubService`.

```
public interface GitHubService {
    @GET("users/{user}/starred") Observable<List<GitHubRepo>> getStarredRepositories(@Path("user") String userName);
}
```

* Create the `GitHubClient` class. This will be the object we will interact with to make network calls from the UI-level.

```
public class GitHubClient {

    private static final String GITHUB_BASE_URL = "https://api.github.com/";

    private static GitHubClient instance;
    private GitHubService gitHubService;

    private GitHubClient() {
        Retrofit retrofit = new Retrofit.Builder().baseUrl(GITHUB_BASE_URL).build();
        gitHubService = retrofit.create(GitHubService.class);
    }

    public static GitHubClient getInstance() {
        if (instance == null) {
            instance = new GitHubClient();
        }
        return instance;
    }

    public Observable<List<GitHubRepo>> getStarredRepos(@NonNull String userName) {
        return gitHubService.getStarredRepositories(userName);
    }
}
```