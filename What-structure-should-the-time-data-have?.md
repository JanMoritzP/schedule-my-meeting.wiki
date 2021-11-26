I propose an array of strings that are iterated over. These strings should have the following structure:
`{
participantId: {id},
times: {
    {priority: {number},
    timeSlot: [date:time, date:time]}
    .
    .
    .
    }
}`

That should do it for now