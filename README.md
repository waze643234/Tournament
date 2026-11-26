```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;

public static class Tournament
{
    private class TeamStats
    {
        public string Name { get; }
        public int Wins { get; set; }
        public int Draws { get; set; }
        public int Losses { get; set; }

        public int MatchesPlayed => Wins + Draws + Losses;
        public int Points => Wins * 3 + Draws;

        public TeamStats(string name) => Name = name;
    }

    public static void Tally(Stream inStream, Stream outStream)
    {
        var teams = new Dictionary<string, TeamStats>();

        using (var reader = new StreamReader(inStream, leaveOpen: true))
        {
            string? line;
            while ((line = reader.ReadLine()) != null)
            {
                if (string.IsNullOrWhiteSpace(line))
                    continue;

                var parts = line.Split(';');
                if (parts.Length != 3)
                    continue;

                string homeName = parts[0].Trim();
                string awayName = parts[1].Trim();
                string result = parts[2].Trim();

                if (!teams.TryGetValue(homeName, out var home))
                    teams[homeName] = home = new TeamStats(homeName);

                if (!teams.TryGetValue(awayName, out var away))
                    teams[awayName] = away = new TeamStats(awayName);

                switch (result)
                {
                    case "win":
                        home.Wins++;
                        away.Losses++;
                        break;
                    case "loss":
                        home.Losses++;
                        away.Wins++;
                        break;
                    case "draw":
                        home.Draws++;
                        away.Draws++;
                        break;
                }
            }
        }

        var lines = new List<string>
        {
            $"{"Team",-30} | {"MP",2} | {"W",2} | {"D",2} | {"L",2} | {"P",2}"
        };

        var sortedTeams = teams.Values
            .OrderByDescending(t => t.Points)
            .ThenBy(t => t.Name, StringComparer.Ordinal);

        foreach (var team in sortedTeams)
        {
            lines.Add(
                $"{team.Name,-30} | {team.MatchesPlayed,2} | {team.Wins,2} | {team.Draws,2} | {team.Losses,2} | {team.Points,2}");
        }

        using var writer = new StreamWriter(outStream, leaveOpen: true);
        writer.Write(string.Join("\n", lines));
        writer.Flush();
    }
}
```
