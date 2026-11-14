# mrtpk.github.io
This site is build using Jekyll minima. The theme was modified to suit my needs.

More details on minima theme is at it's [repo](https://github.com/jekyll/minima).

## Environment Setup:

#### We need Ruby development kit and Jekyll for building this site:
+ Install `ruby+dev-kit` from [ruby installer page](https://rubyinstaller.org/downloads/). I installed all the packages.
+ Install the jekyll and bundler gems - `gem install jekyll bundler`

#### If you want to edit this repo:
+ Clone this repo - `git clone https://github.com/mrtpk/mrtpk.github.io.git`
+ cd to `mrtpk.github.io` folder
+ Checkout `builder` branch - `git checkout builder`
+ Update bundle - `bundle update`
+ Install bundle - `bundle install`

#### If you want to create a new website:
+ Create new Jekyll project `jekyll new project_name`
+ cd to `project_name` folder
+ Update bundle - `bundle update`
+ Install bundle - `bundle install`

#### Build website and host it on your local machine:
+ To build the site to `_site` folder - `bundle exec jekyll build`
+ Run website locally at `http://127.0.0.1:4000/` - `bundle exec jekyll serve` 

## Some tips:
+ The `minima` theme will be installed locally on your system at `bundle show minima`. We can copy layouts and include files and edit them to suit our needs.
+ To add `favicon` to jenkyll minima - Add `<link rel="shortcut icon" type="image/png" href="{{ 'path to the favicon' }}">` to `<head>` tag.
+ Since the GitHub Pages [doesn't support](https://pages.github.com/versions/) the Jekyll plugin [`jekyll-paginate-v2`](https://github.com/sverrirs/jekyll-paginate-v2) I'm using, I'm uploading static pages to the `master` branch and then deploying the site. This is achieved using [`publish.sh`](https://github.com/mrtpk/mrtpk.github.io/blob/builder/publish.sh). The script generates static web pages from builder branch and then updates it in the master branch.
+ Don't forget to add `./assets/CNAME` file to the root. This is to make sure that Google domain and Github page works well.

If you have any feedback or questions, feel free to raise an issue.

## Publishing (automated, since 2026-11-14)
+ Posts come from the public `kaizen` repo: `_posts` is a git submodule of `https://github.com/mrtpk/kaizen.git`. The private `kaizen-drafts` repo is never built.
+ `.github/workflows/publish.yml` (on `builder`, the default branch) moves `_posts` to the latest kaizen `master`, builds with Jekyll, checks the build, and deploys to GitHub Pages.
+ Runs on: a push to `builder`, a manual run, and every **Monday at 07:00 IST** (weekly schedule).
+ **A new kaizen post is NOT live until the next Monday run.** To publish it at once, run:
  `gh workflow run publish.yml -R mrtpk/mrtpk.github.io` (or Actions tab > publish > Run workflow).
+ GitHub stops the schedule after 60 days with no activity in this repo. If posts stop appearing, start one manual run; it re-enables the schedule.
+ Check a run: `gh run list -R mrtpk/mrtpk.github.io -w publish -L 3`. The run summary shows the kaizen commit and the post count.
+ GitHub settings it needs: Pages source = "GitHub Actions" (custom domain `www.thomaspaul.dev`), and `builder` allowed in the `github-pages` environment's deployment branches.
+ `_config.yml` sets `timezone: Asia/Kolkata` (post URLs use IST dates) and a strict build (bad front matter or Liquid fails the build).
+ Rollback: set the Pages source back to the `master` branch, which holds the last static build from `publish.sh`.
+ `publish.sh` is now a local build check (or the fallback after a rollback).
