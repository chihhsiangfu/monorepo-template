---
name: docs-to-pdf
description: Convert documents to a PDF
disable-model-invocation: true
---

Convert documents to a PDF

## Steps

1. Read the files the user gives, or every file in the folder path they give, in detail
2. Ask every question in "Questions to ask" below
3. Make the PDF following "Requirements"
4. Use Goal Set to set a goal: keep checking that the PDF meets a high quality bar, and keep revising until it does

## Questions to ask

| Question                                       | Options                                                                                            |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| PDF file name                                  | User enters it                                                                                     |
| PDF size and orientation                       | A4 portrait, A4 landscape, 16:9 landscape                                                          |
| Purpose                                        | Slides for a talk, a software user manual for clients, a software spec for engineers               |
| Style                                          | Dark cover + light body, dark cover + dark body, light cover + light body, light cover + dark body |
| Cover title and info                           | User enters it                                                                                     |
| Cover logo                                     | User enters it                                                                                     |
| Cover asset (e.g. a fade-out background image) | User enters it                                                                                     |

## Requirements

- Rich visuals: add illustrations where they help, or explain the text with SVG
- When the text has a URL or video link, use its thumbnail as an illustration where it fits
- Present it to a high standard, with very detailed visuals
