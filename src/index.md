---
title:  ER Triage Wait-Time Monitor
---

# ER Triage Wait-Time Monitor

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
  height: 360,
  marginBottom: 60,
  y: {grid: true, label: "Average Wait Time (minutes)"},
  x: {label: null},
  marks: [
    Plot.ruleY([15], {stroke: "#dc2626", strokeDasharray: "4,4", strokeWidth: 2}),
    Plot.ruleX(triageData, {
      x: "level",
      y1: 0,
      y2: "waitMin",
      stroke: d => d.level.startsWith("Red") ? "#dc2626" :
                   d.level.startsWith("Orange") ? "#f97316" :
                   d.level.startsWith("Yellow") ? "#eab308" : "#16a34a",
      strokeWidth: 3
    }),
    Plot.dot(triageData, {
      x: "level",
      y: "waitMin",
      r: 9,
      fill: d => d.level.startsWith("Red") ? "#dc2626" :
                 d.level.startsWith("Orange") ? "#f97316" :
                 d.level.startsWith("Yellow") ? "#eab308" : "#16a34a",
      tip: true
    }),
    Plot.text(triageData, {x: "level", y: "waitMin", text: d => `${d.waitMin}m`, dy: -16}),
    Plot.ruleY([0])
  ]
}))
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