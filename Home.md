**Agile board** [trello.com](https://trello.com/b/wRiaI90q/chriba-v2-0)

## Viktige artiklar
- [Installering](https://github.com/Fr3dric0/chriba2/wiki/Installering)

## Commits
Ein god praktis for `commits` ligg her
[Semantic commits](https://seesparkbox.com/foundry/semantic_commit_messages)

Gjer du endringar som er større enn `hot-fix`, så bør du vurdere å skrive lengre commits

```
commit title (Slik som i semantisk commit meldingar. Presens form)

Lengre beskrivelse, 
bakgrunn og begrunnelse for kva gjerast og kvifor detter vart gjort
```

## Branch namn
Ein kan prøve å gje branch namn på følgande måte:
```
<issuetype>-<issuenum>-<branch name>
# E.x
 Issue type
     |
     |issue number
     |    | 
     |    |   Branch namn (Kort og konsist)
    _|_  _|_ _____|___
    feat-10-client-403
```
**Issue type**

|Prefix   | Bruksområde                                           |
|:-------:|-------------------------------------------------------|
| wip     | Works in progress; stuff I know won't be finished soon|
| feat    | Feature I'm adding or expanding                       |
| bug     | Bug fix or experiment                                 |
| junk    | Throwaway branch created to experiment                |
| doc     | Custom: Brukt for branches relatert til dokumentasjon |

Denne måten å gje namn på er inspirert av Git-flow, med nokre modifikasjonar

#### Ref: 
- [git-style-guide](https://github.com/chrisjlee/git-style-guide)
- [git-flow](http://nvie.com/posts/a-successful-git-branching-model/)

## Pull Request
Pull request skal gå til `develop`, slik at vi kan holde master rein.

Ellers er det viktig å hugse at før ein legger inn pull request, 
så har ein på førehand sjekka koden opp mot styleguides. 
Slik at vi slepp å bruke tid på dette under QA.

Det kan også vere greit å bruke litt tid på å fortelle kva du har gjort, og begrunne vala ein har gjort.


