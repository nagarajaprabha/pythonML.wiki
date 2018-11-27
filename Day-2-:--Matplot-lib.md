### #Solution for Dynamic Markers
`def Analyze(aspect, playersList):`

    `markerList = ["o", "p", "d", "h", "s", "D", "H", "p", "d", "*", "."]`

    `for p in playersList:`

        `plt.plot(aspect[Pdict[p]], ls="--", marker=markerList[Pdict[p]], label=playersList)`

    `plt.ticklabel_format(style="plain")`

    `plt.xticks(list(range(len(Seasons))), Seasons, rotation=17)`

    `plt.xlabel("Season")`

    `plt.title("Salary Vs S
***
eason")`

    `plt.legend(bbox_to_anchor=(1,1)) #shift+tab to check parameters`
    `plt.show()`

`Analyze(Games, ["James"])`

***

`Analyze(Salary, ["James", "David"])`

`Analyze(FieldGoals, Players)`

`Analyze(np.nan_to_num(FieldGoals/Games), Players)`


### #Solution for Dynamic Markers

def Analyze(aspect, playersList):
    markerList = ["o", "p", "d", "h", "s", "D", "H", "p", "d", "*", "."]
    for p in playersList:
        plt.plot(aspect[Pdict[p]], ls="--", marker=markerList[Pdict[p]], label=playersList)
    plt.ticklabel_format(style="plain")
    plt.xticks(list(range(len(Seasons))), Seasons, rotation=17)
    plt.xlabel("Season")
    plt.title("Salary Vs Season")
    plt.legend(bbox_to_anchor=(1,1)) #shift+tab to check parameters
    plt.show()
Analyze(Games, ["James"])
Analyze(Salary, ["James", "David"])
Analyze(FieldGoals, Players)
Analyze(np.nan_to_num(FieldGoals/Games), Players)


2. Create Matxi from List
