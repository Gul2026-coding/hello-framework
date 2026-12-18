---
title: Omarchy ER Triage Wait-Time Monitor
---

# Omarchy ER Triage Wait-Time Monitor

A digital health plugin prototype designed to track Emergency Department doctor-to-patient wait times by triage category against a 15-minute urgent response target.

## Wait-Time Performance vs. 15-Minute Target

```js
const triageData = [
  {level: "Red (Immediate)", waitMin: 4, patients: 12},
  {level: "Orange (Very Urgent)", waitMin: 18, patients: 27},
  {level: "Yellow (Urgent)", waitMin: 52, patients: 64},
  {level: "Green (Standard)", waitMin: 110, patients: 91}
];

display(Plot.plot({
  title: "ER Average Wait Time by Triage Category",
  subtitle: "Red dashed line marks the 15-minute urgent clinical target",
  marginLeft: 145,
  x: {grid: true, label: "Average Wait Time (minutes)"},
  y: {label: null},
  marks: [
    Plot.ruleX([15], {stroke: "#dc2626", strokeDasharray: "4,4", strokeWidth: 2}),
    Plot.barX(triageData, {
      x: "waitMin",
      y: "level",
      fill: d => d.level.startsWith("Red") ? "#dc2626" :
                 d.level.startsWith("Orange") ? "#f97316" :
                 d.level.startsWith("Yellow") ? "#eab308" : "#16a34a",
      tip: true
    })
  ]
}));
```

## Triage Cohort Summary

```js
display(Inputs.table(triageData, {
  columns: ["level", "waitMin", "patients"],
  header: {
    level: "Triage Category",
    waitMin: "Avg Wait (min)",
    patients: "Patients Logged"
  }
}));
```