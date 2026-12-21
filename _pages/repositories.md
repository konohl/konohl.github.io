---
layout: page
permalink: /repositories/
title: Repositories
description: Molecular cluster structures and energies from our ongoing research, openly available.
nav: true
nav_order: 4
---

<style>
  /* Scoped Fe4Ni9 / Fe5Ni8 / Fe3Ni10 / Fe13 / Ni13 / Fe14Ni41 / (SO2)13 / OH-(H2O)26 cards — not in theme SCSS. */
  .repositories-users {
    align-items: stretch !important;
  }
  .repositories-users-molecular {
    margin-top: 0;
  }
  #molecular-clusters {
    margin-top: 2.4rem;
  }
  #metal-surfaces {
    margin-top: 2.4rem;
  }
  #github-repositories {
    margin-top: 2.4rem;
  }
  .repo.repo-fe4ni9, .repo.repo-fe3ni10, .repo.repo-fe13, .repo.repo-ni13, .repo.repo-fe5ni8, .repo.repo-fe14ni41, .repo.repo-so2-13, .repo.repo-oh-h2o-26, .repo.repo-ni3fe-111 {
    flex: 1 1 50%;
    width: 50%;
    max-width: 50%;
    display: flex;
    align-items: stretch;
  }
  .fe4ni9-card, .fe3ni10-card, .fe13-card, .ni13-card, .fe5ni8-card, .fe14ni41-card, .so2-13-card, .oh-h2o-26-card, .ni3fe-111-card {
    display: flex;
    align-items: center;
    box-sizing: border-box;
    width: 100%;
    height: 100%;
    margin: 0;
    padding: 8px 10px 8px 12px;
    text-align: left;
    color: #434d58;
    background: #fff;
    border: 1px solid #e4e2e2;
    border-radius: 4.5px;
    font-family: "Segoe UI", Ubuntu, "Helvetica Neue", Roboto, sans-serif;
    font-size: 11.5px;
    font-weight: 600;
    line-height: 1.3;
  }
  @media (min-width: 768px) {
    .fe4ni9-card, .fe3ni10-card, .fe13-card, .ni13-card, .fe5ni8-card, .fe14ni41-card, .so2-13-card, .oh-h2o-26-card, .ni3fe-111-card {
      aspect-ratio: 467 / 195;
      height: auto;
    }
  }
  .fe4ni9-card__body, .fe3ni10-card__body, .fe13-card__body, .ni13-card__body, .fe5ni8-card__body, .fe14ni41-card__body, .so2-13-card__body, .oh-h2o-26-card__body, .ni3fe-111-card__body {
    flex: 1 1 auto;
    min-width: 0;
    display: grid;
    grid-template-columns: 14px max-content 1fr;
    column-gap: 6px;
    row-gap: 2px;
    align-items: center;
  }
  .fe4ni9-card__title, .fe3ni10-card__title, .fe13-card__title, .ni13-card__title, .fe5ni8-card__title, .fe14ni41-card__title, .so2-13-card__title, .oh-h2o-26-card__title, .ni3fe-111-card__title {
    grid-column: 1 / -1;
    margin: 0 0 4px;
    color: #2f80ed;
    font-size: 12.5px;
    font-weight: 600;
    line-height: 1.2;
    white-space: nowrap;
  }
  .fe4ni9-card__row, .fe3ni10-card__row, .fe13-card__row, .ni13-card__row, .fe5ni8-card__row, .fe14ni41-card__row, .so2-13-card__row, .oh-h2o-26-card__row, .ni3fe-111-card__row {
    display: contents;
    color: #434d58;
    font-size: 11.5px;
    font-weight: 600;
  }
  .fe4ni9-card__icon, .fe3ni10-card__icon, .fe13-card__icon, .ni13-card__icon, .fe5ni8-card__icon, .fe14ni41-card__icon, .so2-13-card__icon, .oh-h2o-26-card__icon, .ni3fe-111-card__icon {
    width: 14px;
    height: 14px;
    fill: #4c71f2;
  }
  .fe4ni9-card__label, .fe3ni10-card__label, .fe13-card__label, .ni13-card__label, .fe5ni8-card__label, .fe14ni41-card__label, .fe4ni9-card__value, .fe3ni10-card__value, .fe13-card__value, .ni13-card__value, .fe5ni8-card__value, .fe14ni41-card__value, .so2-13-card__label, .so2-13-card__value, .oh-h2o-26-card__label, .oh-h2o-26-card__value, .ni3fe-111-card__label, .ni3fe-111-card__value {
    white-space: nowrap;
    color: #434d58;
    font-size: 11.5px;
    font-weight: 600;
  }
  /* (SO2)13 Method value is longer than on the metal cards; allow this one line to wrap so it does not run under the ring. */
  .so2-13-card__title + .so2-13-card__row .so2-13-card__value {
    white-space: normal;
  }
  .fe4ni9-card__value a, .fe3ni10-card__value a, .fe13-card__value a, .ni13-card__value a, .fe5ni8-card__value a, .fe14ni41-card__value a, .so2-13-card__value a, .oh-h2o-26-card__value a, .ni3fe-111-card__value a {
    color: inherit;
    text-decoration: none;
    font-weight: 600;
  }
  .fe4ni9-card__value a:hover, .fe3ni10-card__value a:hover, .fe13-card__value a:hover, .ni13-card__value a:hover, .fe5ni8-card__value a:hover, .fe14ni41-card__value a:hover, .fe4ni9-card__value a:focus, .fe3ni10-card__value a:focus, .fe13-card__value a:focus, .ni13-card__value a:focus, .fe5ni8-card__value a:focus, .fe14ni41-card__value a:focus, .so2-13-card__value a:hover, .so2-13-card__value a:focus, .oh-h2o-26-card__value a:hover, .oh-h2o-26-card__value a:focus, .ni3fe-111-card__value a:hover, .ni3fe-111-card__value a:focus {
    text-decoration: underline;
  }
  .fe4ni9-card__ring, .fe3ni10-card__ring, .fe13-card__ring, .ni13-card__ring, .fe5ni8-card__ring, .fe14ni41-card__ring, .so2-13-card__ring, .oh-h2o-26-card__ring, .ni3fe-111-card__ring {
    display: block;
    flex: 0 0 auto;
    width: 108px;
    height: 108px;
    margin-left: 8px;
    object-fit: contain;
  }
  /* Dark mode: match the github-readme-stats "dark" card beside it. */
  html[data-theme="dark"] .fe4ni9-card, html[data-theme="dark"] .fe3ni10-card, html[data-theme="dark"] .fe13-card, html[data-theme="dark"] .ni13-card, html[data-theme="dark"] .fe5ni8-card, html[data-theme="dark"] .fe14ni41-card, html[data-theme="dark"] .so2-13-card, html[data-theme="dark"] .oh-h2o-26-card, html[data-theme="dark"] .ni3fe-111-card {
    background: #151515;
    border-color: #e4e2e2;
    color: #9f9f9f;
  }
  html[data-theme="dark"] .fe4ni9-card__title, html[data-theme="dark"] .fe3ni10-card__title, html[data-theme="dark"] .fe13-card__title, html[data-theme="dark"] .ni13-card__title, html[data-theme="dark"] .fe5ni8-card__title, html[data-theme="dark"] .fe14ni41-card__title, html[data-theme="dark"] .so2-13-card__title, html[data-theme="dark"] .oh-h2o-26-card__title, html[data-theme="dark"] .ni3fe-111-card__title {
    color: #fff;
  }
  html[data-theme="dark"] .fe4ni9-card__icon, html[data-theme="dark"] .fe3ni10-card__icon, html[data-theme="dark"] .fe13-card__icon, html[data-theme="dark"] .ni13-card__icon, html[data-theme="dark"] .fe5ni8-card__icon, html[data-theme="dark"] .fe14ni41-card__icon, html[data-theme="dark"] .so2-13-card__icon, html[data-theme="dark"] .oh-h2o-26-card__icon, html[data-theme="dark"] .ni3fe-111-card__icon {
    fill: #79ff97;
  }
  html[data-theme="dark"] .fe4ni9-card__row, html[data-theme="dark"] .fe3ni10-card__row, html[data-theme="dark"] .fe13-card__row, html[data-theme="dark"] .ni13-card__row, html[data-theme="dark"] .fe5ni8-card__row, html[data-theme="dark"] .fe14ni41-card__row, html[data-theme="dark"] .fe4ni9-card__label, html[data-theme="dark"] .fe3ni10-card__label, html[data-theme="dark"] .fe13-card__label, html[data-theme="dark"] .ni13-card__label, html[data-theme="dark"] .fe5ni8-card__label, html[data-theme="dark"] .fe14ni41-card__label, html[data-theme="dark"] .fe4ni9-card__value, html[data-theme="dark"] .fe3ni10-card__value, html[data-theme="dark"] .fe13-card__value, html[data-theme="dark"] .ni13-card__value, html[data-theme="dark"] .fe5ni8-card__value, html[data-theme="dark"] .fe14ni41-card__value, html[data-theme="dark"] .so2-13-card__row, html[data-theme="dark"] .so2-13-card__label, html[data-theme="dark"] .so2-13-card__value, html[data-theme="dark"] .oh-h2o-26-card__row, html[data-theme="dark"] .oh-h2o-26-card__label, html[data-theme="dark"] .oh-h2o-26-card__value, html[data-theme="dark"] .ni3fe-111-card__row, html[data-theme="dark"] .ni3fe-111-card__label, html[data-theme="dark"] .ni3fe-111-card__value {
    color: #9f9f9f;
  }
  html[data-theme="dark"] .fe4ni9-card__value a, html[data-theme="dark"] .fe3ni10-card__value a, html[data-theme="dark"] .fe13-card__value a, html[data-theme="dark"] .ni13-card__value a, html[data-theme="dark"] .fe5ni8-card__value a, html[data-theme="dark"] .fe14ni41-card__value a, html[data-theme="dark"] .so2-13-card__value a, html[data-theme="dark"] .oh-h2o-26-card__value a, html[data-theme="dark"] .ni3fe-111-card__value a {
    color: inherit;
  }
  /* Match the (SO2)13 card: let the Method value wrap so it stays clear of the ring. */
  .ni3fe-111-card__title + .ni3fe-111-card__row .ni3fe-111-card__value {
    white-space: normal;
  }
  /* Keep the square nitrogen-site map sharp, and show it about 13% smaller than the ring slot so it clears the text. */
  .ni3fe-111-card__ring {
    width: 94px;
    height: 94px;
  }
  @media (max-width: 767.98px) {
    .repositories-users {
      align-items: center !important;
    }
    .repo.repo-fe4ni9, .repo.repo-fe3ni10, .repo.repo-fe13, .repo.repo-ni13, .repo.repo-fe5ni8, .repo.repo-fe14ni41, .repo.repo-so2-13, .repo.repo-oh-h2o-26, .repo.repo-ni3fe-111 {
      flex: 1 1 100%;
      width: 100%;
      max-width: 100%;
    }
    .fe4ni9-card, .fe3ni10-card, .fe13-card, .ni13-card, .fe5ni8-card, .fe14ni41-card, .so2-13-card, .oh-h2o-26-card, .ni3fe-111-card {
      height: auto;
    }
  }
  @media (max-width: 575.98px) {
    .fe4ni9-card, .fe3ni10-card, .fe13-card, .ni13-card, .fe5ni8-card, .fe14ni41-card, .so2-13-card, .oh-h2o-26-card, .ni3fe-111-card {
      flex-direction: column;
      align-items: stretch;
    }
    .fe4ni9-card__title, .fe3ni10-card__title, .fe13-card__title, .ni13-card__title, .fe5ni8-card__title, .fe14ni41-card__title, .so2-13-card__title, .oh-h2o-26-card__title, .ni3fe-111-card__title {
      white-space: normal;
    }
    .fe4ni9-card__ring, .fe3ni10-card__ring, .fe13-card__ring, .ni13-card__ring, .fe5ni8-card__ring, .fe14ni41-card__ring, .so2-13-card__ring, .oh-h2o-26-card__ring, .ni3fe-111-card__ring {
      width: 110px;
      height: 110px;
      margin: 6px auto 0;
    }
    .ni3fe-111-card__ring {
      width: 96px;
      height: 96px;
    }
  }
</style>

{% if site.data.repositories.github_users %}

## Metal clusters

<div class="repositories repositories-users d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/fe4ni9_card.liquid %}
  {% include repository/fe5ni8_card.liquid %}
  {% include repository/fe3ni10_card.liquid %}
  {% include repository/fe13_card.liquid %}
  {% include repository/ni13_card.liquid %}
  {% include repository/fe14ni41_card.liquid %}
</div>

## Molecular clusters

<div class="repositories repositories-users repositories-users-molecular d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/so2_13_card.liquid %}
  {% include repository/oh_h2o_26_card.liquid %}
</div>

## Metal surfaces

<div class="repositories repositories-users repositories-users-molecular d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/ni3fe_111_card.liquid %}
  {% include repository/ni3fe_100_card.liquid %}
  {% include repository/ni3fe_110_card.liquid %}
</div>

{% endif %}

## GitHub Repositories

{% if site.data.repositories.github_repos %}

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}
