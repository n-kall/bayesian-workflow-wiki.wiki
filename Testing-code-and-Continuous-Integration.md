# R

- adding `Config/testthat/parallel: true` and `Config/testthat/edition: 3` to the DESCRIPTION file allows tests to be run in separate processes (this is important to get around issues when running RStan and CmdStanR in the same session)